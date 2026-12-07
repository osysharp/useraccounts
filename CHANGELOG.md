# Osysharp.UserAccounts — changes

## 3.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AccountsAppName()` → `Accounts.AppName()`
  - `AccountsLink(…)` → `Accounts.Link(…)`
  - `AccountsPageFacts()` → `Accounts.PageFacts()`
  - `AddressIsProven(account)` → `account.AddressIsProven()`
  - `Admit(account)` → `account.Admit()`
  - `AskAddressFor(…)` → `AddressChangeRequest.AskAddressFor(…)`
  - `CancelMyAddressChange()` → `EmailCheck.CancelMyAddressChange()`
  - `ChangeAddressFor(…)` → `AddressChangeRequest.ChangeAddressFor(…)`
  - `Claim(check, …)` → `check.Claim(…)`
  - `ClearSecondFactor(account)` → `account.ClearSecondFactor()`
  - `ConfirmAddressChange(…)` → `User.ConfirmAddressChange(…)`
  - `ContinueSignIn(account)` → `account.ContinueSignIn()`
  - `DropSpentPresence()` → `PresenceProof.DropSpent()`
  - `EndPresenceOf(…)` → `PresenceProof.EndFor(…)`
  - `EraseAccount(account)` → `account.Erase()`
  - `ForgetAccountAddress(account)` → `account.ForgetAddress()`
  - `ForgetSecondFactorStep(account)` → `account.ForgetSecondFactorStep()`
  - `GiveManagedAccountAnAddress(…)` → `ManagedAccountAddress.Give(…)`
  - `HasNoWayIn(account)` → `account.HasNoWayIn()`
  - `IsManaged(account)` → `account.IsManaged()`
  - `MailDoorCode(…)` → `OneTimeCode.MailDoorCode(…)`
  - `MakeManagedAccount(…)` → `ManagedAccountRequest.Make(…)`
  - `MarkOf(…)` → `Providers.MarkOf(…)`
  - `MaskedEmail(…)` → `Accounts.MaskedEmail(…)`
  - `MaskedPhone(…)` → `Accounts.MaskedPhone(…)`
  - `Me()` → `Accounts.Me()`
  - `MoveAccountForTheDesk(…)` → `User.MoveAccountForTheDesk(…)`
  - `MustEnrol(account, …)` → `account.MustEnrol(…)`
  - `MustProveAddress(account)` → `account.MustProveAddress()`
  - `MyAddress()` → `Accounts.MyAddress()`
  - `MyPasskeys()` → `Accounts.MyPasskeys()`
  - `MyPhone()` → `Accounts.MyPhone()`
  - `MyProviders()` → `Accounts.MyProviders()`
  - `MySecondFactor()` → `Accounts.MySecondFactor()`
  - `NewSecondFactorSetup(…)` → `Accounts.NewSecondFactorSetup(…)`
  - `NumberToText(account)` → `account.NumberToText()`
  - `OfferedSignInProviders()` → `Providers.Offered()`
  - `PasskeyHandle(account)` → `account.PasskeyHandle()`
  - `PasskeyOrigin()` → `PasskeyCeremony.Origin()`
  - `PasswordProblem(…)` → `Accounts.PasswordProblem(…)`
  - `PresenceCodeStep(…)` → `User.PresenceCodeStep(…)`
  - `PresenceFactorSince(…)` → `PresenceProof.FactorSince(…)`
  - `PresencePasswordFits(…)` → `User.PresencePasswordFits(…)`
  - `Prove(check)` → `check.Prove()`
  - `ProveDoorCode(…)` → `User.ProveDoorCode(…)`
  - `ProvePhoneCode(account, …)` → `account.ProvePhoneCode(…)`
  - `ProvePresence(…)` → `PresenceProof.Issue(…)`
  - `ProveStepUp(check, …)` → `check.Prove(…)`
  - `ProviderIcon(…)` → `Providers.IconOf(…)`
  - `ProviderIdentityOf(…)` → `Providers.IdentityOf(…)`
  - `ProviderKind(…)` → `Providers.KindOf(…)`
  - `ProviderLabel(…)` → `Providers.NameOf(…)`
  - `ProviderMark` → `Providers.ProviderMark` (a class)
  - `ProviderOnlyProblem(…)` → `User.ProviderOnlyProblem(…)`
  - `ProviderSignInAddress(…)` → `Providers.SignInAddress(…)`
  - `ProviderWayOf(…)` → `SignInChallenge.ProviderWayOf(…)`
  - `RenamePasskey(…)` → `PasskeyCredential.Rename(…)`
  - `SecondFactorRequired(account)` → `account.SecondFactorRequired()`
  - `SignUpAtDoor(…)` → `User.SignUpAtDoor(…)`
  - `SpendPendingChangesForTheDesk(…)` → `EmailCheck.SpendPendingChangesForTheDesk(…)`
  - `SpendStepUp(…)` → `StepUp.Spend(…)`
  - `StartPresence(…)` → `PasskeyCeremony.StartPresence(…)`
  - `StartStepUp(…)` → `StepUp.Start(…)`
  - `TakePresence(…)` → `PresenceProof.Spend(…)`
  - `TextPhoneCode(account, …)` → `account.TextPhoneCode(…)`
  - `TokenHash(…)` → `Accounts.TokenHash(…)`
  - `Verified(…)` → `Accounts.Verified(…)`
- No longer public, so a project cannot call them: `AccountAddressChangeMail`, `AccountsBrand`, `AccountsQrCode`, `AddressCodeStep`, `AddressDomain(…)`, `AddressMailProblem(…)`, `AsksForCode(…)`, `AskTheNewAddress(…)`, `Asserted(…)`, `CameThrough(…)`, `ChallengeLifetime()`, `ChallengeMissesAllowed()`, `ChangeTitle(…)`, `CleanCode(…)`, `CodeDigits(…)`, `CodeFingerprint(…)`, `CodeFits(account, `CodeLifetime()`, `CodeMatching(…)`, `CodeMissesAllowed()`, `ConfirmLine(…)`, `ConfirmPasswordStep`, `DropLapsedSeals(…)`, `Enrolling(…)`, `EnrolmentLifetime()`, `EnrolOrAdmitByTheProvider(account, `EnsureVerification(account)`, `ErasedAddress(…)`, `GrantNewAccountRoles(account, `HoldsASecondFactor(account)`, `IsFirstPerson(…)`, `IsFirstProofOfAPassword(check)`, `IsPasskeyChange(…)`, `IssueCode(account, `IssueRecoveryCodes(account)`, `KeptNumber(…)`, `KeyInGroups(…)`, `LabelOf(…)`, `LiveCodes(…)`, `LiveCodesOf(account, `MailsADay()`, `MailsAnHour()`, `ManagedAddress()`, `MayMailACheck(account, `MissesAllowed()`, `MissWindow()`, `NewCode()`, `NewEnrolment(…)`, `NoTrailingDot(…)`, `NotThroughAProvider()`, `PasskeyLifetime()`, `PasskeyLine(…)`, `PasskeysAllowed()`, `PasskeySite()`, `PasswordProvesNoFactor(…)`, `PhoneForCallsLine(…)`, `PhonesOffered()`, `PresenceActHash(…)`, `PresenceActLength()`, `PresenceCeremonyLapsed()`, `PresenceLifetime()`, `ProvenOwner(…)`, `ProvenPastAFactor(…)`, `ProviderFactorCountsFor(…)`, `ProviderMarksOf(…)`, `ProviderOnlyDomains(…)`, `ProviderRuleIn(…)`, `ProviderTypeName(…)`, `ProvingTextsToANumberADay()`, `QrRuns(…)`, `RecoveryFingerprint(…)`, `RefuseAnUnfitAct(…)`, `RefuseOffTheRule(account, `RefuseWhenLockedOut(account)`, `RefuseWhileTheNumberIsTheStep(account)`, `RefuseWithoutTheSecondStep(…)`, `ReplaceAnUnprovenAddress(…)`, `RequireCode(account, `ResetLifetime()`, `SealToKeep(…)`, `SecondStepHolderOf(…)`, `SendCheck(account, `SignInHoldersOf(…)`, `SignInHoursOf(…)`, `SignInWithTextedCode(pending, `SignUpWithProvider(…)`, `SpendChallenge(pending)`, `SpendEnrolment(…)`, `StartOver(account)`, `StepCounts(…)`, `StepCountsAsPresence(…)`, `StepMeetsTheRule(account, `TellAddressIsTaken(…)`, `TextCode(account, `TextedChallenge(…)`, `TextedSecondStep(account)`, `TextOnceAnHour(…)`, `TextsADay()`, `UseYourFactor()`, `UseYourTextedStep()`, `VerificationLifetime()`, `WayOfChallenge(pending)`, `WayOfEnrolment(…)`, `WaysIn(account)`, `WrongCode()`, …)`.
- Removed: `ManagedAccountsOf(…)` (list a guardian's accounts with `ManagedAccountRequest.Where(r => r.Guardian == guardian && r.Account != null)`), and the 1.5 form `NumberThisAccountMayProve(account, …)` (`account.TextPhoneCode(…)` keeps and proves a number).
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- The mail components (`AccountVerifyMail`, `AccountResetMail`, `AccountPasskeyMail` and the rest) are no longer public:
  `AccountMails` draws them, and an override writes its own mail or calls `base.<Mail>(…)` to keep the kit's.
- The sign-in doors (`[AuthMethod]`: `SignIn`, `SignUp`, `AddPasskey`, `ProvePhone`, …) stay top-level, each in a file of its
  own: a call to one is unchanged.
- A name the app calls the kit by in `osy run` is the member's: `osy run Accounts.NewSecondFactorSetup`.
- `PasskeyNotAddedLine(…)` is gone: the account page writes "No passkey was added. …" where it shows it.
- The ticket is minted by `User.Mint`: under an organisation's two-step rule, a platform that knows the kit's mint only as a
  top-level `Mint` refuses every sign-in. Run 3.x on the platform release that carries PLATFORM-1109.
- A project moves when it bumps the kit: `use Osysharp.UserAccounts@3;`, then the calls above.

## 2.4.0
- An address change somebody asks for another account (`AskAddressFor`) decides whether the account's address was ever
  proven from what is stored, whoever its run reads as. Before, it read the account's `EmailVerifiedAt`, which
  Osysharp.Identity 0.12.0 hides from readers who may not see another account's activity; while the run reads as the
  system the answer was right, and it now stays right if the run is ever given an actor of its own. Nothing an app
  writes changes.

## 2.2.1
- Adding a passkey on the account page always says how it ended. When nothing was kept — the passkey prompt was closed or
  timed out, the browser could not make one, or the app refused it — the page says "No passkey was added." and why, and
  the list does not change. It still says so after the dialog closes: a Cancel, Escape or press outside made while the
  device was asking used to close the dialog once the add had ended and take its answer with it, so a failed add looked
  like one that worked. Each failure is also written to the app's log ("A passkey was not added: …").
- Closing the passkey prompt while setting a passkey up at sign-in, or while confirming a change with a passkey, now
  says nothing was added or changed, instead of nothing at all.

## 2.2.0
- `AskAddressFor(account, newAddress, reason, askedBy)`: somebody who looks after the app's people moves an account to a new
  address WITHOUT vouching for it — the desk's `ChangeAddressFor` still vouches, and applies at once. Who may is the new
  `[Extensible] virtual policy AsksAddressChangesFor` (nobody by default; Osysharp.UserManagement adds its own run). Its run
  (`AssistedAddressChange`, `AddressChangeRequest.MustProve`) trusts the new address only once it is proven:
  - an account whose address was never proven gets the new one in its place, still unproven: a fresh link and code go to
    it, every link and code to the old one is spent, and every session ends;
  - an account whose address IS proven keeps signing in with it: the new one gets a confirmation (the account moves, and
    every session ends, when it is opened), and the old one is told who asked (`AccountMails.AddressChangeAskedFor`,
    `AccountAddressChangeAskedMail`) with the link that calls it off. The request's state is the new
    `AddressChangeState.Asked` ("Waiting for the new address"), appended after `Moved`.
  The confirmation to the new address names who asked (`AccountMails.VerificationAskedFor`, `AccountVerifyAskedMail`)
  instead of saying "You asked".
- The new mail's words are translated into Swedish and Arabic in the kit.

## 2.1.0
Presence can now say which factor answered and since when, so an app can decide for itself how young a factor may be. Nothing
that was there changes:
- `PresenceProof` keeps the id of the passkey that proved it: `CredentialId` (null for the authenticator-app way).
- `PresenceFactorSince(proof)` is a new public read. For the signed-in account's own live, untaken proof it answers a
  `PresenceFactor`: `Way` ("passkey" or "app") and `Since`, when that passkey was added (or the authenticator was turned on).
  `Since` is null when that cannot be read; read null as "added just now". For a proof that is not live, taken, or someone
  else's, `Way` is "" and `Since` null. It reads no secret and does not spend the proof: ask it before `TakePresence`.
- The 72-hour rule is not in the kit. `TakePresence` and `ProvePresence` are unchanged: for an app's own acts a proof from a
  factor added a minute ago passes exactly as before. Only Admin's organization approvals (votes, seats, gains) count a
  passkey or authenticator once it is 72 hours old, by reading `PresenceFactorSince`; an organization's founding Owner is
  excepted while the organization is under 72 hours old. An app that wants the same rule for an act of its own reads
  `PresenceFactorSince` itself.
- No app has to change. `use Osysharp.UserAccounts@2;` still takes this version.

## 2.0.1
- A presence refused for want of a factor says "Add a passkey or two-step sign-in to approve this." — the kit's own words
  for any act an app asks presence for. 2.0.0 said "…to approve deploys", one app's act, to every app.
- The presence refusals (`StartPresence`, `ProvePresence`, an act presence is not proven for) and "Two-step sign-in is
  required here — sign in again." are translated into Swedish and Arabic in the kit, so an app that speaks either has
  nothing of the kit's left to translate.

## 2.0.0
The code step of a sign-in answers a `SignInStep` in place of a ticket string, so it can say "set a factor up next". The
calls that changed (the old spelling is gone; nothing forwards to it):
- `SignInWithCode(string challenge, string code) -> string` → `SignInWithCode(string challenge, string code) -> SignInStep`.
- `SignInWithTextedCode(SignInChallenge pending, string code) -> string` → `SignInWithTextedCode(SignInChallenge pending,
  string code) -> SignInStep`.

What a caller does with the step it gets back:
- `Ticket` set: signed in, as the string was — hand it to `Session.SignIn` (`SignInWithCode(challenge, code).Ticket`).
- `MustEnrol`: the code was right and this account must set up a second factor that counts before it is signed in (it chose
  a texted code under a rule that does not count one). Set one up with `EnableSecondFactor` or `AddPasskey`, passing the step's
  `Enrolment` token as the proof of the first step; `Account` is the address to label the authenticator app with. No ticket.
- Every field empty: the code does not fit — ask for it again on the same challenge (the empty string, before).
- A thrown `ValidationException`, as before: the challenge is spent or expired, the account has had too many wrong codes, or
  (a texted code) the account holds a factor of its own and must use it — show its sentence and start again.

`use Osysharp.UserAccounts@2;` in place of `@1`; nothing else in an app changes unless it calls `SignInWithCode` itself.

`RecordMiss` is `internal`: only the kit's own code checks write a miss. It had no caller outside the kit.

Also in 2.0.0, presence for one act:
- Presence: proof, once and for one named act, that the signed-in person is acting, kept as a `PresenceProof`.
  `StartPresence(act)` starts a passkey ceremony for this account and act (only its own passkeys, user verification
  required); `ProvePresence(act, …)` takes the answer, or the password and a current authenticator code, and answers a
  proof; `TakePresence(proof, act)` is true once, for the same account and act, within five minutes. A recovery code, a
  texted or mailed code, a provider and a ticket's claims never prove presence; a code already used (at sign-in or for
  presence) never proves again, and every wrong password, code or passkey counts toward the account's lockout.
  `StepCountsAsPresence(way)` says which second steps count, from the same list the two-step rule asks.
- `EndPresenceOf(account)` ends an account's live proofs; a sign-out everywhere, a new password and a reset second step
  call it.
- A presence ceremony is never a sign-in or a confirmation, and those are never presence.

Also in 2.0.0 (prepared as 1.17.0, which was never published):
- Two-step sign-in for everyone (`AccountsSetup.SecondFactorForAll`, an organisation's lock): every account signs in with an
  authenticator code, a passkey or, where `ProviderFactorCounts` allows it, the provider's own second factor through the
  organisation's pin (its own sign-in client, or a Microsoft tenant its provider-only rule names; never Google). A texted code never counts. An account with
  none sets one up at sign-in.
- `AccountsSetup.SignInHours` (1–12, an organisation's range): every ticket ends that many hours after the sign-in. 12, the
  default, adds no end.
- `SignInRulePolicy.SecondFactorForAll(account)` and `SignInHours(account)`: an app's override adds two-step sign-in and
  lowers the hours, never lifts the app's own.
- Every ticket the kit issues comes from one function; a changed password's fresh ticket needs the second step too (an
  account that must use it and gave no code is refused, and nothing is changed).
- While a sign-in has an end of its own (hours under 12), it starts no MCP or CLI sign-in until the platform admits the
  kit's capped tickets there.
- An account that has a second factor of its own (an authenticator app or a passkey) uses it: a sign-in that needs a second
  step never sends it to set one up, an enrolment token is refused for it, and `EnableSecondFactor` and `AddPasskey` add a
  factor to it only past one of its own, never on the password alone. `EnableSecondFactor` takes `passkeyToken` and
  `passkeyResponse` for an account that signs in with a passkey. `RemovePasskey` too takes one of the account's passkeys, or
  the password and the authenticator's code, never the password alone.
- `SignInWithCode` answers a `SignInStep` (its `Ticket`, as the code step's answer was) in place of a string. An account
  that must use two-step sign-in and chose a texted code is texted first, and past the code `SignInWithCode` answers
  `MustEnrol` (the set-up), never a ticket; its password alone no longer reaches the set-up. The sign-in page goes on to it.
- A texted second step is a factor the password alone does not get past: `EnableSecondFactor` and `AddPasskey` refuse an
  account that holds one on its password (it turns the texted step off first, which asks for a texted code; under a rule
  that asks for a factor, its sign-in texts it and then sets one up). `SetSmsSecondStep(…, true)` refuses an account that holds a
  passkey, and `ProvePhone` and `ProvePhoneCode` no longer move a number that is the account's texted step.
- The platform holds every ticket of the app to `SecondFactorForAll` and `SignInHours`, its own password and provider doors
  too, whatever `app.AuthBootstrap` the app states.
  Needs platform 0.24.0 (`Security.SignInStepRequired`, the four-argument `Security.IssueJwt`): the release these ship in.

## 1.13.0
- Its organization-policy settings name their area from the platform's list (`Area = OrgPolicyArea.SignIn`), not as text.
  Needs platform 0.23.0 (`minPlatform "0.23.0"`): an older platform refuses this version by its floor.
