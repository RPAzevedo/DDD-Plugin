---
name: tactical-patterns
description: >
  Eric Evans' DDD tactical patterns (Domain-Driven Design, Chs. 5–6): Value
  Object, Entity, Aggregate, Domain Event, Domain Service, Repository, Factory,
  Module. Use when reviewing aggregate boundaries, distinguishing entities from
  value objects, identifying missing domain events, evaluating repository
  contracts, assessing factory usage, or spotting anemic or primitive-obsessed
  domain models. Provides per-pattern intent, concrete detection signals for
  both misuse and absence, Ruby/Rails idiom examples, remediation sketches, and
  pattern interactions.
user-invocable: false
---

# DDD Tactical Patterns

A reference for Eric Evans' tactical model-building blocks as described in *Domain-Driven Design* (Chs. 5–6). The tactical patterns are the structural vocabulary of a domain model — what *kinds* of things exist (identity-bearing entities, attribute-defined values, consistency-bounded aggregates) and how they are constructed, stored, and talked about.

Tactical patterns are not a universal requirement. They have a real cost in up-front modeling, a learning curve for teams, and they only pay off when combined with strategic clarity — a well-chosen Bounded Context with a Core Domain worth modeling deeply. Generic CRUD, admin tooling, reporting, and thin integration layers are usually fine without them.

This document defines the eight patterns, each with the same structure:

- **Intent** — what the pattern establishes, in one or two sentences.
- **Signals** — concrete things to look for in code, covering both **misuse** (the pattern is applied wrong) and **absence** (the pattern is missing where it would help).
- **Not a violation when** — conditions under which the apparent signal is benign.
- **Remediation sketch** — what a good application of the pattern looks like.
- **Interactions** — how the pattern reinforces or depends on neighbors.

Ruby/Rails idioms appear inline as illustrative examples. The patterns themselves are language-agnostic; the Ruby notes sharpen detection in the ecosystem this reference is most often used against.

## Contents

1. [Value Object](#1-value-object)
2. [Entity](#2-entity)
3. [Aggregate](#3-aggregate)
4. [Domain Event](#4-domain-event)
5. [Domain Service](#5-domain-service)
6. [Repository](#6-repository)
7. [Factory](#7-factory)
8. [Module](#8-module)
9. [Applying these patterns](#applying-these-patterns)

---

## 1. Value Object

**Intent.** Model a concept whose identity does not matter — only its attributes. Value objects are defined by their values, equality is structural, and they are immutable. Two instances with the same attributes are interchangeable. Value objects carry domain rules that would otherwise be scattered across primitive manipulations.

**Signals.**
- **Misuse — mutable "value objects".** A class named like a value (`Money`, `Address`, `DateRange`) with setters, or whose methods mutate `self` instead of returning a new instance.
- **Misuse — identity on conceptual values.** `==` compared by object reference or database ID on a thing whose meaning is purely its attributes.
- **Absence — primitive obsession.** Core concepts carried as raw primitives: `String` for email, phone, country code; `BigDecimal` plus a separate `String` currency for money; `Integer` for percentages; `Time` pairs for date ranges. The same validation, parsing, or formatting logic recurs at multiple call sites because the concept has no home.
- **Absence — Ruby: hash-shaped domain concepts.** `Hash` or `OpenStruct` used to carry a domain concept across layers (`{ amount: 100, currency: "USD" }`) with three or more call sites indexing by the same keys.
- **Absence — Ruby: no structural equality primitive in use.** No `Data.define`, `Struct`, `dry-struct`, or hand-rolled `==`/`hash`/`eql?` where value equality matters; `Comparable` not mixed in where ordering is a domain concept.

**Not a violation when.** The value is genuinely one-off and narrow (a local coordinate pair used only inside one method). Do not introduce a value object with no reuse and no rules.

**Remediation sketch.** Name the concept and define it as an immutable value object. In Ruby, `Money = Data.define(:amount, :currency) do ... end` with arithmetic methods that return new `Money`s; `Email = Data.define(:value) do ... end` with a validating constructor. Replace primitives at boundaries; the value object's existence becomes proof of validity.

**Interactions.** Value objects are the raw material of Aggregates (as attributes of entities) and of Closure of Operations in supple design. Well-placed value objects make Entities smaller and Assertions cheaper — an invariant checked in a value object constructor need not be restated on every entity that holds it.

---

## 2. Entity

**Intent.** Model a concept defined by continuity and identity — a thing whose existence is tracked across time and state changes. Entities have equality by ID (not by attributes), a lifecycle, and behavior that enforces the rules of their own state transitions.

**Signals.**
- **Misuse — identity where none is needed.** A class with a generated ID whose meaning is fully captured by its attributes (a `MoneyRecord` with an ID; an `AddressRecord` per user). Identity is incidental to persistence, not to the domain.
- **Misuse — equality by reference.** No custom `==` / `hash` / `eql?`; two objects representing the same entity compare as unequal.
- **Absence — anemic entity.** A class that is nothing but accessors, `validates`, and `has_many` — all behavior and state transitions live in surrounding services. The entity cannot enforce its own invariants.
- **Absence — Ruby: ActiveRecord as the whole domain.** `ActiveRecord::Base` subclasses with callbacks, validations, and associations but no domain methods; all verbs (`ConfirmOrder`, `CancelOrder`) live in `app/services/*_service.rb`.
- **Absence — Ruby: `update(attrs)` as catch-all mutator.** Attribute-level updates driven from controllers (`order.update(params)`) with no named state transitions (`order.confirm!`, `order.cancel!`). The model cannot refuse an illegal transition because it doesn't know what transitions exist. Includes **FK-as-domain-operation**: `item.update!(analytical_schema_id: id)` or `post.update!(author_id: id)` where the foreign key change *is* a named domain transition (assigning a schema, reassigning authorship) that deserves a method — `item.assign_schema!(schema)` — so the entity can validate the transition rather than silently accept the write.
- **Misuse — Ruby: missing ID-based equality.** No `==` override on the AR model or on a PORO entity wrapping the record; collection operations depend on object identity.

**Not a violation when.** The class is a supporting record with no behavior (an audit log row, an event payload). These don't need entity semantics and shouldn't be forced into them.

**Remediation sketch.** Push behavior onto the entity so that state transitions have names (`order.confirm!`, `account.withdraw(amount)`). Each named method encodes the invariants and raises on illegal transitions. For a heavy AR model, either enrich the model directly or wrap it in a PORO domain entity that delegates persistence — both are legitimate.

**Interactions.** Entities are roots of Aggregates. They hold Value Objects as attributes. Their named state transitions are often the source of Domain Events. Anemic entities are the single most common signal that Domain Services have been overused.

---

## 3. Aggregate

**Intent.** Draw a consistency boundary around a cluster of related entities and value objects. One entity — the **root** — is the only external reference point. External code holds references only to the root; all traversal to interior members goes through root methods. A single transaction modifies exactly one aggregate. The root enforces the aggregate's invariants.

**Signals.**
- **Misuse — no explicit root.** Associations traversed from the outside in either direction (`order.line_items.first.update(...)` called from a controller or service). External code treats the object graph as a public API.
- **Misuse — multi-aggregate transactions.** `ActiveRecord::Base.transaction do ... end` blocks that modify two unrelated roots together, quietly coupling them. The hidden variant is an `after_create` / `after_commit` callback on one aggregate that `create!`s records in another (e.g. `User after_create` creating a `Space` and `SpaceMembership`) — the multi-aggregate transaction is invisible to the caller. Prefer an explicit factory that names the compound operation. Also a Domain Event signal — see §4.
- **Misuse — god-aggregate.** A single root with dozens of child collections, accumulating invariants from unrelated concerns. Usually a sign that separate aggregates have been fused because they share a parent in the DB schema.
- **Misuse — single-entity aggregate that should merge.** An aggregate with one entity and no invariants, often a value object wearing an entity costume to get an ID.
- **Misuse — Ruby: `accepts_nested_attributes_for`.** Controllers driving mutation deep into the child graph by way of parameter hashes. The root has no opportunity to enforce the invariant.
- **Misuse — Ruby: child AR models `save!`-ed directly.** `line_item.save!` called from outside the root rather than `order.add_line_item(...)` routing through the root.
- **Misuse — Ruby: controller reshapes the aggregate via `update_all` / `<<` / `delete`.** `Child.where(id: ...).update_all(position:, parent_id:)` or `parent.children << other` or `parent.children.delete(other)` called from a controller action. Reordering, linking, or moving children across parents is aggregate-internal behavior performed as attribute writes from outside the root. The class-level `Model.where(id:)` form is especially telling — it bypasses the root's scope entirely.
- **Absence — no aggregate concept at all.** `app/models/` is flat; every record is equally a root; invariants are enforced only as database constraints and ad-hoc service checks.

**Not a violation when.** A transaction genuinely needs two aggregates to change together and you have accepted the coupling explicitly — e.g., a saga step or a domain-events-based eventual consistency mechanism you've chosen on purpose. The pattern is a default, not a law.

**Remediation sketch.** Pick the root. Make all external references go through it (`Order#add_line_item`, `Order#apply_discount`). Scope transactions to the root. Break god-aggregates along invariant boundaries: things that must be consistent together stay together; things that don't, don't. Replace `accepts_nested_attributes_for` flows with explicit root methods.

**Interactions.** Aggregates are the unit of Repository. They are the emitters of Domain Events. They depend on Entities (root and internal) and Value Objects (attributes). Factories exist to construct aggregates in a valid state.

---

## 4. Domain Event

**Intent.** Name something meaningful that happened in the domain — a past-tense fact about a state change. Domain events decouple the aggregate that underwent the change from the downstream reactions (notifications, projections, cross-aggregate coordination), and they make the history of the domain explicit in the language.

**Signals.**
- **Absence — cascading direct calls.** An entity's mutator calls three other services to notify, log, update a projection. Reactions are wired into the aggregate as direct dependencies.
- **Absence — side effects in persistence callbacks.** `after_save` / `after_commit` callbacks that send emails, enqueue jobs, update other models, or **create records in other aggregates** (`User after_create :create_personal_space` that `Space.create!`s and adds a `SpaceMembership`). The fact ("OrderConfirmed", "UserRegistered") is implicit in a DB write; its meaning lives in scattered hooks, and cross-aggregate creation fires invisibly in tests that only meant to save the first record. This is also an Aggregate-coupling signal — see Aggregate §3.
- **Misuse — events as RPC commands.** Event names in imperative form (`SendConfirmationEmail`, `UpdateInventory`) indicating the publisher is telling a specific subscriber what to do rather than announcing what happened.
- **Misuse — events without aggregate context.** An event payload that doesn't identify the aggregate and version it came from; listeners cannot correlate or replay.
- **Misuse — Ruby: ActiveSupport::Notifications as RPC.** `ActiveSupport::Notifications.instrument("charge", ...)` used to trigger business logic rather than observe.
- **Misuse — Ruby: `Wisper` / `dry-events` with imperative names.** `broadcast(:send_email, ...)` rather than `broadcast(:order_confirmed, ...)`.

**Not a violation when.** The reaction is *truly* internal to the aggregate (updating its own state) or the use case is a simple command-response that warrants no cross-cutting listeners. Don't introduce events where a method call suffices.

**Remediation sketch.** Name the event in past tense after a domain fact (`OrderConfirmed`, `PaymentCaptured`, `ShipmentDispatched`). Record it on the aggregate as part of the state transition (`order.events << OrderConfirmed.new(order_id:, at:)`), publish after commit, let listeners subscribe by name. Move side-effecting callbacks into explicit event handlers.

**Interactions.** Domain Events are emitted by Aggregates as part of Entity state transitions. They are the glue for cross-aggregate coordination where a multi-aggregate transaction would otherwise be required. They depend on well-named Bounded Contexts to mean anything.

---

## 5. Domain Service

**Intent.** Model an operation that is a meaningful domain concept but does not naturally belong to any single entity or value object — usually because it coordinates across multiple aggregates or because the operation has no natural home on a thing. Domain services are stateless and named in the ubiquitous language.

**Signals.**
- **Misuse — transaction script masquerading as a service.** A service whose work is mutating a single aggregate through a sequence of attribute-level changes. The logic belongs on the aggregate; the service is a stand-in for anemic entity behavior.
- **Misuse — stateful "service".** Instance variables accumulating state across steps; a `call` method that depends on prior calls. That is an entity (or a saga), not a service.
- **Misuse — service as orchestrator-of-everything.** A `CheckoutService` that validates, prices, reserves inventory, charges, and notifies. Name each responsibility and push it where it belongs; reserve the service for what genuinely spans aggregates.
- **Misuse — Ruby: `app/services/*_service.rb` with `call`-only interface.** A population of `SomethingService` classes, each mutating one aggregate. This is the canonical transaction-script smell in Rails.
- **Misuse — Ruby: `ApplicationService` base class.** A framework around service objects that suggests services are the primary carrier of behavior — often a sign that the domain has been hollowed out.

**Not a violation when.** The operation genuinely spans aggregates (`TransferFunds.call(from:, to:, amount:)`, `SettlePeriod.call(period:)`) or coordinates with an external system in a way that doesn't belong on any domain object.

**Remediation sketch.** For single-aggregate logic, move it onto the aggregate root as a named method. Keep domain services for cross-aggregate operations and genuinely stateless domain computations. Name the service after the domain concept, not the mechanism (`TransferFunds`, not `AccountUpdater`).

**Interactions.** Domain Services complement Entities and Aggregates; they do not replace their behavior. Over-use of services correlates strongly with Entity anemia and is often the first thing to fix.

---

## 6. Repository

**Intent.** Give clients a collection-like interface to aggregate roots, hiding the persistence mechanism. A repository answers "find me the aggregate by identity or by specification" and "store this aggregate." It trades in aggregate roots, not child entities, not rows, not DTOs.

**Signals.**
- **Misuse — DAO leakage.** A "repository" that returns `ActiveRecord::Relation`, exposes query builders, or forces callers to chain `.where(...).includes(...).order(...)`. Persistence concepts leak through the abstraction.
- **Misuse — repositories on non-roots.** `LineItemRepository`, `OrderAddressRepository` — repositories for interior members of an aggregate, bypassing the root.
- **Misuse — generic `IRepository<T>`.** A mechanical `BaseRepository` providing `find`, `all`, `save` for every model. Generic repositories rarely correspond to domain vocabulary.
- **Misuse — repository returning DTOs.** Read-model types in place of aggregates, mixing reporting concerns into a write-side abstraction.
- **Absence — no repository layer at all.** `Model.where(...)`, `find_by`, `includes` chains called from controllers and services. No boundary between the domain and persistence.
- **Absence — Ruby: scopes as the public query API.** A sprawl of `scope :open, -> { ... }` surfaced everywhere; callers stitch scopes together at arbitrary layers.
- **Absence — Ruby: `find_by` / `includes` leakage.** Query composition performed outside the domain; N+1 fixes via `includes(...)` sprinkled across call sites.

**Not a violation when.** A read model for reporting or UI genuinely wants query flexibility. Don't force it through the write-side repository — give it a separate query interface (CQRS-lite) and keep the repository focused on aggregates.

**Remediation sketch.** Define a per-aggregate repository named for the domain (`OrderRepository#find(id)`, `#store(order)`, `#open_orders_for(customer)`). Push query predicates into named methods or Specifications rather than exposing a query DSL. Keep repositories trading in domain objects, not records or relations.

**Interactions.** Repositories are the external interface to Aggregates. They pair well with Specifications (supple design Ch. 10) as a way to express selection in the domain language. A Factory often works alongside a repository: the factory builds, the repository persists.

---

## 7. Factory

**Intent.** Encapsulate complex construction of an aggregate or value object so that the result is always valid. When creating an object requires multiple inputs, reference resolution, or enforcement of invariants across many fields, a factory makes the construction itself a named, tested, reliable operation.

**Signals.**
- **Misuse — partial-then-mutate construction.** `Model.new(params).tap { |m| m.x = ...; m.y = ...; m.save! }` sequences in controllers or services. The object is briefly in an invalid state, and the rules for making it valid live in the caller.
- **Misuse — construction logic scattered.** Three different callers each build the same aggregate a slightly different way because there is no canonical construction path.
- **Misuse — constructor chains in client code.** Clients expected to know the order and pairing of parameters across several intermediate objects. Sequence knowledge is a factory in disguise.
- **Absence — no invariant check at birth.** Aggregates exist in invalid interim states until an application service happens to finish setting them up. If creation can be interrupted halfway, you have no factory.
- **Absence — Ruby: controllers as factories.** `Order.new(customer:).tap { |o| params[:items].each { |i| o.line_items.build(i) } }.save!` in a controller — the controller carries construction knowledge.
- **Absence — Ruby: FactoryBot as the real factory.** Production code relies on test factories (or mirrors their logic) because no production factory exists. Test fixtures should mimic construction, not own it.

**Not a violation when.** Construction is truly trivial — a value object with two fields, an entity with no invariants beyond its own attributes. A named factory here is ceremony without payoff.

**Remediation sketch.** Introduce a class method on the aggregate root that returns a fully-valid instance: `Order.place(customer:, items:)`. For multi-input or polymorphic construction, a dedicated factory object is justified: `OrderFactory.from_cart(cart)`. Either way, the result is either valid or the factory raises — there is no "draft" phase leaking into the rest of the system.

**Interactions.** Factories construct Aggregates, often using Value Objects as inputs. They pair with Repositories (factory builds, repository persists). An aggregate with no factory and no trivial constructor is a signal that Assertions are too weak.

---

## 8. Module

**Intent.** Partition the model along conceptual lines, named from the ubiquitous language. A module is a named region of the model with internal cohesion and a clear story — not a folder named after a technical layer.

**Signals.**
- **Misuse — technical-layer modules.** Inside the domain layer, subdivisions by mechanism (`controllers/`, `services/`, `dtos/`, `validators/`) rather than by domain concept.
- **Misuse — module without a story.** A namespace that groups types which have no domain relationship, usually formed by historical accident or alphabetical proximity.
- **Misuse — cross-module chatter.** Types in module A reach freely into module B's internals. The module boundary is decorative; actual coupling is flat.
- **Absence — flat `app/models/`.** Rails default: every model at the top level, no conceptual grouping. The ubiquitous language has no imprint on the code's geography.
- **Absence — Ruby: Rails conventional folders as the only partitioning.** `app/models/`, `app/services/`, `app/jobs/` without any `app/domain/<context>/` or engine-based bounded contexts.
- **Absence — Ruby: `lib/` dumping ground.** `lib/` used for anything non-Rails, with no conceptual grouping.

**Not a violation when.** In the application layer, organizing by layer (`controllers/`, `jobs/`) is correct — that *is* the concept. The violation is when technical layering colonizes the domain.

**Remediation sketch.** Introduce domain-named modules inside the domain layer: `app/domain/billing/`, `app/domain/shipping/`, `app/domain/inventory/`. Each holds the entities, value objects, aggregates, services, and repositories of one bounded context (or subdomain within it). In larger systems, promote modules to Rails engines for hard isolation. Rename conceptually empty modules after the domain concept they actually serve.

**Interactions.** Modules are the organizational container for Aggregates, Entities, Value Objects, Services, and Repositories. They depend on strategic clarity (Bounded Contexts, subdomains) to have meaningful names. Weak modules usually indicate weak strategic design — tactical patterns cannot rescue an un-modeled domain.

---

## Applying these patterns

- **Strategic before tactical.** A tactical review of a code region with no clear Bounded Context is mostly guessing. If the boundary is unclear, name that first — it will reorder the findings.
- **Ruby examples are illustrative.** The patterns are language-agnostic. In non-Ruby codebases, translate the signals into the target language's idioms — the misuse and absence categories remain the same.
