# Osysharp.UserAccounts

Sign-in for a business app, done properly once. Every app that people sign in to needs the same things: sign in, sign
up (or not — some apps are invitation-only), a forgotten password, a changed password, a changed address, and proof
that an address is really theirs. Each of them is easy to get almost right. This kit gets them right, with the pages,
and the app writes **its roles and one setting**:

```osy
// app.osy
use Osysharp.Identity@0;
use Osysharp.Mail@1;
use Osysharp.UserAccounts@3;
use Osysharp.EmailTemplates@0;
use Osysharp.Ui;
use Osysharp.Workflow;
```

```osy
// model/auth.osy
using Osysharp.UserAccounts;

[Role] enum AppRole { Authenticator, Agent, Lead }       // Authenticator: the role the sign-in flow runs as
app.Accounts = new AccountsSetup { AppName = "Acme Support", SignupRole = AppRole.Agent, FirstAccountRole = AppRole.Lead };
```

That is all of it. The kit serves its own pages at its own routes — `/login`, `/sign-up`, `/forgot-password`,
`/reset-password/{token}`, `/verify-email/{token}`, `/cancel-address-change/{token}` and `/account`, the addresses its mail links to — and wires the app's
sign-in (`app.AuthBootstrap`, `app.Auth`) itself, so `osy user add` works and every flow is reachable by a signed-out
visitor.

To use a page of your own instead, declare a component with the kit page's name — it takes the page over, at the
kit's route or wherever your `[Route]` puts it:

```osy
[Route("/login")] [AllowAnonymous] [Render(CSR)]
component SignInPage() { render { MyFrame { SignInForm(); } } }
```

| Sign in | Sign up |
|---|---|
| ![The sign-in page](docs/sign-in.png) | ![The sign-up page](docs/sign-up.png) |

| Forgotten password | The signed-in account page |
|---|---|
| ![Asking for a reset link](docs/forgot-password.png) | ![One row per change: address, password, two-step sign-in, phone](docs/account.png) |

Every colour, face and size on these pages is a theme token, so the app's own theme restyles them.

## What it guarantees

- **The password hash is the sign-in flow's alone** — never read or written by anyone signed in, their own included,
  on `User` and on every type an app derives from it.
- **A wrong address takes as long as a wrong password**, and gets the same answer, so sign-in never tells a stranger
  which addresses have accounts.
- **A reset link** is a mailed secret, stored only as a hash, that works once and for one hour. Pressing the button
  twice mails once; using one link spends the others.
- **Nobody can fill an inbox from your pages.** A reset link is mailed to an account at most once a minute, 5 times an
  hour and 20 times a day; a link that proves an address (a new verification, a move's confirmation) at most once a
  minute to one address, 5 times an hour and 20 a day from one account, and 5 an hour and 20 a day to one address
  whichever accounts ask. Past a limit the request is answered exactly as any other and nothing is sent — so the limit
  says nothing about who has an account.
  The trade-off, plainly: because the limits are counted per account and per address, a stranger can spend them. Anybody,
  signed out, can ask for an account's reset link until its limit is used up (5 an hour, 20 a day), and somebody with
  throwaway accounts can use up an address's checks by asking to move to it — the owner's own reset or verification
  mail then waits until the hour or the day has passed. Nothing is taken over and nothing is said to the stranger; the
  limits choose a delayed mail for one person over an inbox anybody can fill.
- **An address is proven by a message it received.** A change of address a person asks for takes effect only from a
  link sent to the NEW address, and the OLD address is told. Nothing else writes the address — not the account, not
  your staff, not a page or an API call (`deny update Email except via ConfirmAddressChange` on `User`). Asking to move
  to an address another account already uses is answered exactly as a free one (the old address is told, the move shows
  as pending) — but the taken address is mailed nothing and the account never moves there, so the page never says which
  addresses have accounts.
- **The old address can call a move off.** Its mail carries a single-use "This wasn't me — cancel the change" link
  (`/cancel-address-change/{token}`): no password, because whoever asked has it. The new address's link and code then
  confirm nothing, and every browser signed in to the account is signed out. The account page's pending-address row
  has a Cancel of its own, for an address typed wrong.
- **Your desk can move an account for somebody who lost their address — on the record.** A person the app names
  (`policy ChangesAccountsFor => IsDesk;` — nobody until it does) calls
  `AddressChangeRequest.ChangeAddressFor(account, newAddress, reason)` — "ID checked at the desk". The account moves at
  once; who did it, when and why is kept; the old address is told it moved and the new one is welcomed — nothing to
  click in either.
- **Signing up first with somebody else's address gets you nothing.** The first time an account's address is proven,
  the link or code proves it only together with the password the account was made with (the sign-up and sign-in
  screens pass it along, so the person who made it is not asked again) — or with a NEW password, which hands the
  account to whoever holds the address and clears every way in set up before: the old password, two-step sign-in, a
  phone, linked providers.
- **Erasing an account leaves no way in.** `account.Erase()`, called from your erasure's run, clears the address,
  the name, the password, two-step sign-in, a phone, linked providers, roles, sessions, every link and code sent to it and
  the outbox's copies of that mail — and keeps the row, which work it did still names.
- **One address, one account**, across every kind of account. A phone number may be proven by several accounts (one
  person, more than one account), each with its own code — and a number shared that way **signs in nobody by text**.
- **Texts are bounded too.** Outside a sign-in's own second step, an account is texted a code for one purpose at most
  once a minute and 5 times an hour, and 10 codes a day in all; one number is texted at most 10 codes a day that prove
  it, however many accounts ask. Which accounts may keep a number for texts is yours to say (`AccountsSetup.Phone`).
- **A phone number says what it is for.** For **calls** — any number, a landline too — it is recorded once the person
  confirms it is them, with no code, and nothing is ever texted to it. For **texts** it must be a mobile: a code is
  texted to it, and only once that code comes back is it ever texted anything (`User.NumberToText` is the one answer to
  where an account may be texted — use it for your own texts too).
- **Sign-up gives only the roles the app chose** (`SignupRole`, and `FirstAccountRole` for the very first account),
  never one the visitor names. `SignupOpen = false` closes it.
- **Changing the password needs the current one**, and the account is told by mail.
- **The hash never reaches the audit trail.**
- **With two-step sign-in on, a password alone signs nobody in** — see below.
- **A passkey signs in with no password and no code**, and only on this app — see below.

## Two-step sign-in

After the password, a six-digit code from an authenticator app on the person's phone — or, when the phone is lost, one
of ten one-time recovery codes. Anybody may turn it on from the account page, and the app says who **must**:

```osy
public class AdminsUseCodes : SecondFactorPolicy {
  public override bool Required(User account) {
    return RoleGrant.Any(g => g.Member == account && (g.Role == AppRole.Admin || g.Role == AppRole.Lead));
  }
}
app.Accounts = new AccountsSetup { AppName = "Acme Support", SecondFactor = new AdminsUseCodes() };
```

Someone who must, and has not set it up, sets it up at sign-in — they are given no ticket until they have.

| The code, after the password | Setting it up | Recovery codes, shown once |
|---|---|---|
| ![The second step of signing in](docs/two-step-code.png) | ![A QR code and the key for an authenticator app](docs/two-step-setup.png) | ![Ten recovery codes on the account page](docs/recovery-codes.png) |

What holds:

- **No ticket before the second factor.** The password answers a short-lived, single-use challenge (kept only as a
  hash); the code turns it into a ticket. A mailed reset link sets a new password and signs nobody in, and the
  platform's own password sign-in (the CLI's) refuses such an account.
- **A code works once** — a code already used is refused, even inside its minute.
- **Guessing is bounded**: five wrong codes end a challenge, and ten on one account in fifteen minutes stop every code
  check for it, the right one included.
- **The authenticator secret is nobody's but the sign-in flow's**, the account's own included, and is stored sealed
  with the app's own key.
- **Recovery codes** are kept only as keyed fingerprints, work once, and a new set spends the old one. Using one — and
  turning two-step sign-in on or off — mails the owner.
- **Turning it off, or new recovery codes, take the password and a current code**; so, while it is on, do a new
  password or address.

## Settings

```osy
app.Accounts = new AccountsSetup {
  AppName = "…",              SignupOpen = true,           SignupRole = AppRole.…,     FirstAccountRole = AppRole.…,
  MinPasswordLength = 10,     RequireVerifiedEmail = false, HomePath = "/",
  Mails = new AccountMails(), // derive to write your own words for each mail; base.<Mail>(…) keeps the kit's
  Kinds = new AccountKinds(), // derive to make your own kind of account on sign-up
  SecondFactor = new SecondFactorPolicy(),   // derive to say who must use two-step sign-in
  AddressProof = new AddressProofPolicy(),   // derive to say whose address must be proven before a first sign-in
  ProvePhones = false,        // accounts keep a phone: for calls (any number, never texted) or for texts (proven by a texted code; SmsSignIn / SmsSecondStep turn it on too)
  Phone = new PhonePolicy(),  // derive (`ForTexts`) to say which accounts may keep a number for texts — every account by default
  LogoUrl = "",               // the app's mark on every sign-in screen: File.Url("public/brand/logo.svg"), or https
  Marks = new ProviderMarks(), // derive to give a sign-in provider's buttons its own mark (GitHub, Google, Microsoft are built in)
  Passkeys = true,            // false: no page offers a passkey, and none signs in
};

// The app's own titles, buttons and links on the sign-in and sign-up pages. One left out shows the kit's words.
app.AccountsWords = new AccountsWords { SignUpLink = "Make an account", SignUpTitle = "Make an account", SignUpButton = "Make it" };
```

`model/AccountsWords.osy` lists every member with the kit's words for it. `ProviderButton` holds `{provider}` where the
provider's name goes.

On a zone, an organisation that registered its own sign-in client in Admin has it offered on its apps' sign-in pages too, after
the app's own providers: `org:<key>`, with the label the organisation gave it ("Continue with Acme Okta") and the mark of its
kind. Only the app's own organisation's clients are offered, only one whose secret is held in that zone, and none off a zone.
`Providers.NameOf(p)` says what a button says and `Providers.KindOf(p)` an `org:` client's kind; a test states them with
`Providers.NameOf.Stub(p => …)` and `Providers.KindOf.Stub(p => …)`, as it states what is offered with `Providers.Offered.Stub`.

Every "Continue with …" and "Link …" button shows its provider's mark. GitHub, Google and Microsoft have theirs built in;
any other provider shows the plain sign-in glyph until the app gives it one, from its own icons:

```osy
public class DeskMarks : ProviderMarks {
  public override Icons For(string provider) { return provider == "Acme SSO" ? Icons.Acme : base.For(provider); }
}
```

## Sign-in only through the provider

`AccountsSetup.ProviderOnly` (an organisation's lock sets it) binds the addresses on its domains to one way in. Every other
way (a password, a reset link, a passkey, a texted code, an app's own door) is refused with "acme.com accounts sign in
with Google.". A subdomain is bound too.

- `google acme.com,acme.se`: a Google sign-in whose sealed hosted domain is one of the domains.
- `microsoft acme.com, <tenant id>`: a Microsoft sign-in from that tenant.
- `client:acme-okta acme.com`: only a sign-in through the organisation's own client `org:acme-okta`. When that client is
  a google kind, the sealed hosted domain must also be one of the domains. The platform checks the client's registered
  issuer when it mints the ticket. The refusal names the client: "acme.com accounts sign in with acme-okta.".
  Such a rule binds the organisation's apps on its zones only. Admin runs no organisation's client, so the rule never
  binds Admin's own sign-in.

`User.ProviderOnlyProblem(value)` says in a sentence what is wrong with a value, or "" when it is a rule. An app's
`SignInRules` (`SignInRulePolicy.ProviderOnly`) can add a binding but can never lift the locked one.

## Staff and their roles

A new account gets the role sign-up gives it. A manager giving staff their roles and taking them back — with a record of
who changed what, deactivating somebody who left, signing a person out everywhere — is **Osysharp.UserManagement**, the user
manager. An app with more than one role usually adds it: `use Osysharp.UserManagement@1;`.

## An account for somebody who never signs in

A child a parent books for, a walk-in at the desk: `ManagedAccountRequest.Make("Sam")` makes a real account with no password and
no address anybody can mail, recorded with who made it and who looks after it. Who may is the app's to say:
`policy MakesManagedAccounts => IsMember;`. Later, `ManagedAccountAddress.Give(account, "sam@example.com")` sends a
link; the account moves there once it is opened, and Sam chooses a password like anybody else. The link is held to the
same limits as any address check, and an address another account uses is answered exactly as a free one — it is mailed
nothing and the account never moves there.

## Your own kind of account

What the app knows about its people goes on a type derived from `User`. Tell sign-up to make it:

```osy
entity Employee : User {
  [MaxLength(60)] string Team = "";
  security {                                     // its own grants — inside the kit's rules, which still hold
    allow read when IsAuthenticated || RoleGrant.IsAuthenticator;
    allow create when RoleGrant.IsAuthenticator;
    allow update when IsAuthenticated || RoleGrant.IsAuthenticator where Id == user.Id;
    allow update when RoleGrant.IsAuthenticator;
  }
}
public class StaffKinds : AccountKinds {
  public override User New(string email, string name) { return new Employee { Email = email }; }
}
app.Accounts = new AccountsSetup { AppName = "Acme Support", Kinds = new StaffKinds() };
```

In security rules `user` is the base `Principal`; `user is Employee` tells the kinds apart.

## Mail

Reset links, verifications and notices go through [Osysharp.Mail](https://osyrin.com/templates/kits/mail/)'s outbox. Until the app names a
sender, mail is **held** — kept, with the reason — and the app still signs people up and resets passwords. Name one,
for example Resend:

```osy
app.Mail = new MailSetup {
  Sender = new ResendSender { ApiKey = Security.IsSecretSet("ResendApiKey") ? Secret.ResendApiKey : "" },
  From = "Acme <noreply@acme.com>",
};
app.Secrets = [ new Secret("ResendApiKey") ];
```

## Passkeys

A passkey is a key pair the person's phone, laptop or security key makes for this app and unlocks with a PIN, a
fingerprint or a face. It signs in with no address typed, no password and no code — it is both steps at once — and a
look-alike page cannot collect it, because the browser offers it only to the app it was made for.

Every app on the kit has it: "Sign in with a passkey" on the sign-in page (where the browser can make passkeys), and a
**Passkeys** section on the account page to add several — the Mac, the phone, a hardware key in a drawer as the spare —
name them, and remove them. An account the app requires two-step sign-in of may set a passkey up instead of an
authenticator app. Once an account has a passkey it may **turn password sign-in off**: the password is removed, so
nothing that knows only passwords (this app's sign-in, the command line's) can sign it in. A lost device is recovered by
another passkey, or by "Forgot your password?", whose mailed link sets a password again.

An app that does without them sets `Passkeys = false` in its `AccountsSetup`: no page offers one, and the sign-in flow
refuses them. An account that has one signs in with its password, and sets one with "Forgot your password?" if it has
none; a passkey is then no second step. The passkeys are kept, and work again when the setting is turned back on.

What holds:

- **Every answer is checked against a challenge the sign-in flow minted** — kept as a hash, alive five minutes, spent by
  the first answer that comes back, right or wrong. An add's challenge is never a sign-in's.
- **The browser's answer must be for this app** — its origin and its host — **and the device must have checked the
  person** (user verification is required, not preferred).
- **A signature counter that does not move forward is refused** — the key may have been copied. (Synced passkeys report
  zero every time, which is not a regression.)
- **A passkey is one account's**: its id is unique here, and its user handle must be its account's.
- **The last way in is never removed**: a passkey goes only while a password, another passkey or a linked provider
  remains, and the password only while a passkey does.
- **Adding or removing one takes proof** — the password (and a code, with two-step sign-in on), or one of the account's
  passkeys — and mails the owner. A stranger who signed up first with somebody's address loses their passkey with
  everything else the moment the owner proves the address.

The checks a browser's answer needs — CBOR, COSE keys, ES256 / RS256 / EdDSA signatures — are the platform's
(`WebAuthn.*`); the prompt is the browser's (`Passkey.Create`, `Passkey.Get`). Everything that decides about an account
is this kit's `model/PasskeyCredential.osy`, `model/PasskeyCeremony.osy`, `model/PasskeyStart.osy`, `model/PasskeyAdding.osy`, `model/PasskeyRegistered.osy`, `model/PasskeyFacts.osy`, `model/PasskeysFacts.osy`, `model/StartPasskeySignIn.osy`, `model/SignInWithPasskey.osy`, `model/AddPasskey.osy`, `model/RemovePasskey.osy`, `model/RemovePassword.osy`, `model/PresenceProof.osy`, `model/Accounts.osy`, `model/User.osy`, in Osy#.

## Building your own on top of it

The pieces are separate on purpose. The forms (`SignInForm` — which carries the code step and the set-up step —
`SignUpForm`, `ForgotPasswordForm`, `ResetPasswordForm(token)`, `VerifyEmailResult(token)`, `AccountSettings`,
`SecondFactorEnrolment`, `RecoveryCodeList`, and `SecondFactorCodeStep(challenge, then)`, the code step alone, for a
form of your own whose sign-in answers a challenge) go in any frame of your own, and the screens (`SignInScreen`, `SignUpScreen`,
`ForgotPasswordScreen`, `ResetPasswordScreen(token)`, `VerifyEmailScreen(token)`, `AccountScreen`) are the kit's pages without
their routes, for a page of your own that takes one over. The flows are ordinary functions — `SignIn`,
`SignUp` (both answer a `SignInStep`: a ticket, a challenge, or "set it up first"), `SignInWithCode`, `RequestPasswordReset`,
`ResetPassword`, `ChangePassword`, `ChangeEmail`, `CancelAddressChange`, `EmailCheck.CancelMyAddressChange`, `VerifyEmail`, `EnableSecondFactor`, `DisableSecondFactor`,
`NewRecoveryCodes`, `StartPasskeySignIn`, `SignInWithPasskey`, `AddPasskey`, `RemovePasskey`, `RemovePassword` — and an app that states its own `app.AuthBootstrap` replaces the kit's wiring whole. A sign-in that is
not a password (a company's identity provider, a code by text message) builds on
[Osysharp.Identity](https://osyrin.com/templates/kits/identity/) directly.

**A door of your own** — say an application to a waitlist, with `SignupOpen = false` — is built from the kit's own
pieces: `User.SignUpAtDoor` makes the account (answering a taken address exactly like a new one) — or, for a door that asks
for an address and nothing else, `OneTimeCode.MailDoorCode` mails a code and `User.ProveDoorCode` takes it back — `User.TextPhoneCode` and
`User.ProvePhoneCode` prove a phone for the account your door has established, and `AccountsSetup.OwnDoor` sends a provider
sign-in for an account your door has not finished with back to the door instead of signing it in.

## Examples

Taken from this package's own tests, which compile and run on every release.

```osy
using Osysharp.Identity;
using Osysharp.UserAccounts;

[Test(AssistedDesk)]
void the_desk_moves_the_account_at_once_and_records_who_and_why() {
  runas (Lead) { AddressChangeRequest.ChangeAddressFor(User.Single(u => u.Email == "bo@desk.test"), "Bo.Home@desk.test", "ID checked at the desk"); }
  runas (AuthBootstrap) {
    // Moved now — no confirmation from either address.
    Assert.Equal("bo.home@desk.test", User.Single(u => u.DisplayName == "Bo").Email);
    Assert.False(User.Any(u => u.Email == "bo@desk.test"));
    // The record: from where, to where, why, and by whom.
    var change = AddressChangeRequest.Single();
    Assert.Equal("bo@desk.test", change.OldAddress);
    Assert.Equal("bo.home@desk.test", change.NewAddress);
    Assert.Equal("ID checked at the desk", change.Reason);
    Assert.Equal(User.Single(u => u.Email == "lead@desk.test").Id, change.MadeBy);
    Assert.Equal(AddressChangeState.Moved, change.State);
    // Both addresses told; nothing to click in either.
    Assert.Equal(1, MailsTo("bo@desk.test", "Your Kit Test Desk address was changed"));
    Assert.Equal(1, MailsTo("bo.home@desk.test", "Your Kit Test Desk account now uses this address"));
    Assert.Equal("", TokenIn("bo.home@desk.test", "/verify-email/"));
    Assert.Equal("", TokenIn("bo@desk.test", "/verify-email/"));
  }
  // Bo signs in with the new address and the password he had.
  runas (AuthBootstrap) { Assert.NotEqual("", SignIn("bo.home@desk.test", "correct-horse-2").Ticket); }
}
```

From [`tests/assisted-change.test.osy`](tests/assisted-change.test.osy).

```osy
using Osysharp.Identity;
using Osysharp.UserAccounts;
using Osysharp.Mail;

[Test(DoorDesk)]
void a_new_and_a_taken_address_are_answered_the_same_step() {
  SignInStep fresh = new SignInStep();
  SignInStep taken = new SignInStep();
  runas (AuthBootstrap) {
    fresh = OneTimeCode.MailDoorCode("newcomer@desk.test");
    taken = OneTimeCode.MailDoorCode("ada@desk.test");
  }
  Assert.True(fresh.MustVerify);
  Assert.True(taken.MustVerify);
  Assert.Equal(fresh.Ticket, taken.Ticket);
  Assert.Equal(fresh.Challenge, taken.Challenge);
  Assert.Equal(fresh.MustConfirmPassword, taken.MustConfirmPassword);
  Assert.Equal("newcomer@desk.test", fresh.Account);
  Assert.Equal("ada@desk.test", taken.Account);
  // Each mailbox got its code; the new address an account with nothing to sign in with, the taken one no second account.
  Assert.Equal(1, DoorMailsTo("newcomer@desk.test"));
  Assert.Equal(1, DoorMailsTo("ada@desk.test"));
  runas (AuthBootstrap) {
    Assert.Equal(1, User.Count(u => u.Email == "ada@desk.test"));
    Assert.True(User.Single(u => u.Email == "newcomer@desk.test").HasNoWayIn());
  }
}
```

From [`tests/door-code.test.osy`](tests/door-code.test.osy).

```osy
using Osysharp.Identity;
using Osysharp.UserAccounts;

[Test(People)]
void opening_the_link_proves_the_address() {
  runas (AuthBootstrap) { SignIn("ada@desk.test", "correct-horse-1"); }   // an unproven account is sent a link
  string token = "";
  runas (AuthBootstrap) { token = TokenIn("ada@desk.test", "/verify-email/"); }
  Assert.NotEqual("", token);
  // Ada's account had its password before its address was proven, so the link proves it WITH that password (her first
  // proof — tests/pre-hijack.test.osy); proven, and signed in as a sign-in would be.
  SignInStep proven = new SignInStep();
  runas (AuthBootstrap) { proven = VerifyEmail(token, "correct-horse-1"); }
  Assert.NotEqual("", proven.Ticket);
  runas (AuthBootstrap) { Assert.NotNull(User.Single(u => u.Email == "ada@desk.test").EmailVerifiedAt); }
  // Once only: opened again it signs nobody in, and says the address is already the account's.
  SignInStep again = new SignInStep();
  runas (AuthBootstrap) { again = VerifyEmail(token, "correct-horse-1"); }
  Assert.True(again.AlreadyProven);
  Assert.Equal("", again.Ticket);
}
```

From [`tests/email.test.osy`](tests/email.test.osy).

## Learn more

- [The Osysharp.UserAccounts reference](https://osysharp.com/reference/security/accounts-kit/)
- [Osysharp.UserAccounts in the package catalogue](https://osysharp.com/packages/#osysharp-useraccounts)
- [The Osy# reference](https://osysharp.com/reference/) — the language, the runtime and every kit
- [`llms-full.txt`](https://osysharp.com/llms-full.txt) — the whole reference and specification as one Markdown file, for a coding agent

## Licence

MIT — see [`LICENSE`](LICENSE).
