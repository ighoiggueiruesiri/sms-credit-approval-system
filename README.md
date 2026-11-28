# SMS Credit Approval System

An internal tool for approving SMS credit top-ups with a **maker-checker workflow**. One staff member raises a top-up request; a different staff member approves or rejects it. Only approved requests change a customer's SMS balance, and every decision is recorded.

## Workflow

1. **Request**: a staff member enters the customer account and the credit amount.
2. **Review**: pending requests are listed (paginated) for an authorising staff member.
3. **Approve**: the customer's balance is updated and the request is stamped with the authoriser, the balance before and after, and the time.
4. **Reject**: the request is closed with no balance change.

## Why it matters

Money-like balances should never be changed by one person alone. Storing the requester, the authoriser and before/after balances gives a full audit trail for every top-up.

## Pages

| Route | Purpose |
|---|---|
| `/` | Staff login |
| `/form` | Raise a top-up request |
| `/record` | Pending requests awaiting approval |
| `/edit/{id}` | Review one request and approve or reject it |
| `/view` | Request history |

## Stack

PHP · Laravel 8 · Blade · MySQL · session-based auth · timestamps in Africa/Lagos

## Run it locally

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

---

Built by [Iruesiri Igho-Iggue](https://github.com/ighoiggueiruesiri) · [Portfolio](https://www.resourcexity.com/portfolio)
