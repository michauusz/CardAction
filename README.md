# CardAction

An ASP.NET Core Web API that returns the actions a user is allowed to perform on a payment card.

Context: recruitment task. The card data comes from an in-memory sample instead of a real card service.

## Problem

A client asks: "which actions can this user perform on this card?" The answer depends on three things:

- **Card type:** `Prepaid`, `Debit`, `Credit`
- **Card status:** `Ordered`, `Inactive`, `Active`, `Restricted`, `Blocked`, `Expired`, `Closed`
- **Whether a PIN is set**

The base list of actions depends on the status (it is the same for all three card types in this task):

| Status | Base actions |
|---|---|
| Ordered, Inactive | ACTION1, 2, 4, 6, 7, 8, 10, 11, 12, 13 |
| Active | ACTION1, 2, 3, 4, 6, 7, 8, 9, 10, 11, 12, 13 |
| Blocked | ACTION3, 4, 5, 6, 7, 8, 9 |
| Restricted, Expired, Closed | ACTION3, 4, 9 |

The PIN then removes some actions:

| Rule | Statuses | Effect |
|---|---|---|
| ACTION6 needs a PIN | Ordered, Inactive, Active | removed when no PIN is set |
| ACTION7 only without a PIN | Ordered, Inactive, Active | removed when a PIN is set |
| ACTION6 and ACTION7 need a PIN when blocked | Blocked | both removed when no PIN is set |

## Solution

```
CardActionService/
├── Controllers/CardActionsController.cs   GET /api/CardActions/{userId}/{cardNumber}
├── Services/
│   ├── CardService.cs             Sample card data (stands in for an external card service)
│   └── AllowedActionService.cs    Base actions from JSON, then applies the rules
├── Rules/                         One class per PIN rule (IActionRule)
├── Resources/allowedActions.json  Base actions per card type and status
└── Models/                        CardType, CardStatus, CardDetails, AllowedActions
CardActionService.Tests/           xUnit tests for the rules and the service
```

Key decisions:

- **The base mapping is data, not code.** `allowedActions.json` holds the actions for every card type and status. Changing which actions a status allows means editing the JSON, with no code change.
- **Each exception is a separate rule.** Every rule implements `IActionRule.ApplyRule(cardStatus, isPinSet, actions)` and removes actions from the list. `AllowedActionService` gets all rules from DI as `IEnumerable<IActionRule>` and applies them in turn. To add a rule, write a new class and register it in `Program.cs`:

  ```csharp
  builder.Services.AddSingleton<IActionRule, MyNewRule>();
  ```

  The existing rules and the service stay unchanged.
- **The card lookup is behind `ICardService`.** `CardService` builds sample data and waits 1 second per call to simulate a call to an external service. A real implementation could replace it without touching the controller or the rules.

## Running it

Prerequisite: [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

```bash
git clone https://github.com/michauusz/CardAction.git
cd CardAction/CardActionService
dotnet run
```

Swagger UI: http://localhost:5119/swagger

### Sample data

There are three users, `User1` to `User3`. Each user has 21 cards, numbered `Card{user}{1..21}` (for example `Card11`, `Card12`, …, `Card121` for `User1`):

- cards 1–7 are `Prepaid`, 8–14 are `Debit`, 15–21 are `Credit`
- within each type the statuses go in order: Ordered, Inactive, Active, Restricted, Blocked, Expired, Closed
- the PIN is set on even-numbered cards

### Examples

```bash
# Prepaid, Ordered, no PIN: ACTION6 removed
curl http://localhost:5119/api/CardActions/User1/Card11
# 200: {"allowedActions":["ACTION1","ACTION2","ACTION4","ACTION7","ACTION8","ACTION10","ACTION11","ACTION12","ACTION13"]}

# Prepaid, Inactive, PIN set: ACTION7 removed
curl http://localhost:5119/api/CardActions/User1/Card12
# 200: {"allowedActions":["ACTION1","ACTION2","ACTION4","ACTION6","ACTION8","ACTION10","ACTION11","ACTION12","ACTION13"]}

# Prepaid, Blocked, no PIN: ACTION6 and ACTION7 removed
curl http://localhost:5119/api/CardActions/User1/Card15
# 200: {"allowedActions":["ACTION3","ACTION4","ACTION5","ACTION8","ACTION9"]}

# Debit, Blocked, PIN set: nothing removed
curl http://localhost:5119/api/CardActions/User1/Card112
# 200: {"allowedActions":["ACTION3","ACTION4","ACTION5","ACTION6","ACTION7","ACTION8","ACTION9"]}

# Unknown user or card
curl http://localhost:5119/api/CardActions/User9/Card11
# 404: Card not found
```

## Tests

```bash
dotnet test
```

22 xUnit tests (with FluentAssertions and Moq):

- each rule class on its own: which statuses it affects, with and without a PIN
- `AllowedActionService` with the real `allowedActions.json` and all three rules, for a Prepaid card in the Ordered, Inactive, Active and Blocked statuses, with and without a PIN

Not covered: the HTTP endpoint, `CardService`, and the Debit and Credit card types.

## Possible improvements

1. **Endpoint tests.** Add integration tests with `WebApplicationFactory` that call `GET /api/CardActions/...`. They check the DI setup and the HTTP responses, not only the rules.
2. **Safer rules.** Let the service pass each request a copy of the base list, so the rules never change the loaded configuration. Rename `RemoveAction7IfNoPinRule` to match what it does (it removes ACTION7 when a PIN *is* set).
3. **Cleaner dependencies.** Move FluentAssertions and Moq from the API project to the test project, where they are used.
