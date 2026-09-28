# Unit of work

Partie's command unit of work commits enlisted resources when the command returns a successful or deprecated result. It rolls them back when downstream work returns a failure, throws, or is cancelled.

## Enable command transactions

Register `[PartieSystemBundle]` to include `UnitOfWorkPartie`. Command handlers receive its `UnitOfWork` as their first argument. Queries do not receive a unit of work through this command contract.

`UnitOfWorkPartie` wraps downstream command work and chooses the transaction outcome when it completes. See [Bundles](Partie-Bundles) for reusable registrations.

## Outcome rules

| Downstream outcome | Unit-of-work action |
|---|---|
| `Success<T>` | Commit |
| `Deprecated<T>` | Commit |
| Any failure result | Roll back |
| Exception or cancellation | Roll back, then rethrow |
| Commit exception | Attempt rollback, then rethrow |

The decision uses the result returned through the pipeline, including changes an inner Partie makes to the handler's result. Enlisted resources are disposed after the outcome is chosen. Rollback cleanup uses a separate bounded cancellation token so an already-cancelled request can still clean up.

## Add a transactional resource

`UnitOfWorkPartie` requests `[Provide] IEnumerable<ITxn>`. Providers can supply exact `ITxn` outputs for resources that implement commit, rollback, and asynchronous disposal. A Provider exposing only its concrete transaction type does not satisfy an exact `ITxn` dependency.

Command handlers can also register callbacks on the supplied unit of work:

```csharp
unitOfWork.AddTxn(
    commit: token => reservation.ConfirmAsync(token),
    rollback: token => reservation.ReleaseAsync(token)
);
```

Here, `reservation` is an application resource whose methods return `Task`. Register it before returning the command result. These callbacks run with the other enlisted transactions.

A later step's context can request `[Provide] UnitOfWork` when it needs the same command unit of work.

## Transaction boundaries

Only enlisted resources participate. Sending an email or writing through an unrelated database connection is not undone by returning a failure. Use the provided transaction-aware writer, an `ITxn` source, or explicit callbacks for work that must follow the command outcome.

The unit of work coordinates resources in sequence. It does not provide an atomic distributed transaction: a rollback attempt cannot guarantee that an already-committed external resource can undo its changes. Choose resources and callbacks with that behavior in mind.

See [Contexts](Partie-Contexts) for collection dependencies and [Results](Partie-Results) for the success, deprecation, and failure cases.
