The Genesis Ecosystem
A sovereign blockchain, a digital and physical currency, and an open participation economy
Genesis is an independent blockchain ecosystem designed to make digital value exchange accessible, verifiable, and useful in everyday life.
It combines a mobile application, a sovereign EVM-compatible blockchain, identity credentials, escrow-protected commerce, physical currency, and a participation-based reward system.
Its central idea is straightforward:
People should be able to participate in the economy, establish trust without unnecessarily exposing personal information, and earn rewards by contributing useful work to the network.
Genesis is designed to support both technically sophisticated operators and ordinary people using a smartphone, physical notes, or an ATM.

1. What Genesis does
The Genesis ecosystem brings together several capabilities:
Digital currency: Transfer and use Genesis Tokens (GEN) for purchases, services, and other transactions.
Physical currency: Obtain and redeem printed Genesis notes, called Gens, at authorized printers and ATMs.
Protected commerce: Buy and sell through an integrated escrow and arbitration system.
Privacy-preserving identity: Prove eligibility, credentials, or qualifications without automatically revealing an entire identity or personal history.
Participation rewards: Earn GEN by operating network infrastructure, verifying activity, developing applications, maintaining physical currency infrastructure, or resolving disputes.
Citizen and resident issuance: Eligible U.S. citizens and residents may claim their applicable federal and state allocations under the Genesis issuance rules.
Open development: Participate in the ongoing development and governance of the ecosystem.
The Genesis application is intended to provide a common interface for these activities, including balances, shopping, selling, token claims, ATM services, physical-note redemption, and community reporting.
Future integrations may include interactive maps, AI-assisted services, and immersive 3D, augmented-reality, and virtual-reality interfaces.
2. How the ecosystem fits together
Genesis is not just a token or a mobile application. It is a collection of independently responsible components.
```mermaid
flowchart TD

    A["People and Businesses"] --> B["Genesis App and Wallet"]
    B --> C["Genesis Blockchain"]
    C --> D["Digital GEN Transfers"]
    C --> E["Escrow and Arbitration"]
    C --> F["Identity and Credentials"]
    C --> G["Issuance and Rewards"]
    C --> H["Physical Note Registry"]
    H --> I["Authorized Printers and ATMs"]
    I --> J["Physical Gens"]
    J --> H
    G --> K["Workers and Contributors"]
The blockchain records authoritative transactions and contract state. The application makes those functions accessible. Identity credentials support eligibility and verification. Printers and ATMs connect digital value with physical notes.
Each component has its own responsibilities and authorization boundaries. A contract that manages identity should not also become the monetary authority; a reward distributor should not independently create new issuance authority.
This separation makes the system easier to audit, maintain, and govern.

3. The Genesis application
The Genesis app is intended to be the everyday interface to the ecosystem.
Users will be able to:
View digital GEN balances and transaction history.
Send and receive GEN.
Shop with participating businesses.
Sell goods and services.
Initiate escrow-protected transactions.
Claim eligible citizen or resident allocations.
Locate participating ATMs and physical-note services.
Obtain and redeem physical Gens.
Manage identity credentials and selectively disclose qualifications.
Report problems, bugs, and suspicious activity.
Participate in network and governance activities.
The application is intended for Android and iOS. Desktop and Raspberry Pi infrastructure can support application distribution, network access, and other services.
Application releases should be distributed through authenticated, verifiable channels. A node's participation in the blockchain does not, by itself, make an application binary trustworthy; release integrity and signing must be independently verifiable.

4. Identity without unnecessary disclosure
Genesis uses a soul-bound token (SBT) identity model.
A soul-bound token is a non-transferable digital credential associated with a person's persistent identity. Unlike an ordinary cryptocurrency token, it is not intended to be bought, sold, or transferred to another person.
Genesis identity is based on a stable identity record rather than a single wallet address.
This distinction matters: a person may link multiple wallets to one identity, but linking additional wallets must not create additional citizen/resident entitlements or duplicate identity-based claims.
Selective disclosure
Users should be able to prove a particular fact without disclosing every detail behind it.
For example, a person may need to prove:
U.S. citizenship.
Residence in a particular state.
Eligibility to operate an ATM.
A professional qualification.
A verified contribution to the network.
Eligibility to participate in arbitration.
The receiving application or contract should receive the proof necessary for the requested activity, not unrestricted access to the person's identity history.
Zero-knowledge proofs
Genesis uses zero-knowledge proof technology where appropriate.
A zero-knowledge proof (ZK proof) allows someone to demonstrate that a statement is true without revealing all the underlying information.
For example, a person may prove that they meet a residency requirement without disclosing unrelated personal information.
The system is designed to avoid storing raw biometric information on-chain. An authoritative identity commitment and cryptographic proofs support enrollment, linking, recovery, and selective credential verification.
Citizenship and residence are independent eligibility bases. A person who is not a U.S. citizen may still qualify for a state-based allocation if they meet the applicable residency requirements.

5. Digital GEN and physical Gens
Genesis supports two forms of currency:
Digital Genesis Tokens (GEN).
Physical Genesis notes, called Gens.
The two forms are connected through authorized issuance, redemption, and note-registration processes.
Digital GEN
GEN is the native token of the Genesis blockchain.
It is designed for:
Everyday transfers.
Escrow-protected purchases.
Merchant settlement.
ATM transactions.
Participation rewards.
Eligible citizen/resident issuance.
Conversion between digital and authorized physical forms.
Genesis is intended to operate without ordinary transaction or use fees. 
This fee-free design applies to ordinary Genesis transactions and services, including transfers, purchases, merchant settlement, and authorized ATM conversion between digital GEN and physical Gens. Users should not be charged a Genesis transaction fee, merchant processing fee, or routine ATM conversion fee.
Network operation, transaction processing, and authorized physical-currency services are intended to be supported through Genesis's established issuance and worker-compensation structure. The protocol is not intended to recover these costs by charging users a fee each time they transact.
A third-party bank, payment provider, or currency-conversion service may have its own charges when an external service is used. Such charges are not Genesis transaction fees and must be disclosed before the user agrees to the external service.
GEN is intended to be compatible with EVM-based applications and token interfaces. Compatibility does not mean that Genesis depends on Ethereum: Genesis is intended to operate as its own sovereign blockchain.
Physical Gens
Physical Genesis notes provide a way to hold and exchange value without requiring a smartphone, electronic wallet, password, or technical knowledge.
The planned denominations are:
Physical denomination
Face value
1 Gen
1 GEN
5 Gens
5 GEN
20 Gens
20 GEN
100 Gens
100 GEN

Authorized printers and ATMs issue and redeem physical notes.
A physical note must be registered and backed by the corresponding digital value before it can circulate as an authorized Genesis note. Redemption and deposit processes must prevent the same value from being spent in both physical and digital form.
Converting between digital GEN and physical Gens
Genesis connects digital GEN and physical Gens through authorized ATMs and note-issuance infrastructure.
Withdrawing physical Gens
A user requests a physical withdrawal through an authorized ATM.
The ATM verifies the user's available digital balance and the requested denomination.
The corresponding digital GEN is locked, reserved, or otherwise made unavailable for ordinary digital spending.
The authorized note-issuance process registers the physical note and associates it with the corresponding backing.
Once issuance is confirmed, the ATM dispenses the physical Gens.
The digital value backing a physical note must not remain freely spendable while that note is authorized to circulate.
Depositing physical Gens
A user presents physical Gens at an authorized ATM.
The ATM scans the note's dynamic QR code and verifies its registration, authorization, and current status.
The system checks that the note has not already been redeemed, invalidated, or reported as compromised.
The note is accepted and its registry status is updated.
The digital GEN previously reserved as backing for the note is released to the user's designated wallet. This is the release of existing GEN, not a new issuance. 
A note must not be credited digitally until the required verification and custody conditions have been satisfied.
Redemption, replacement, and invalidation
When a note is redeemed, its circulating status must end and its corresponding digital backing must be reconciled. Lost, damaged, compromised, or replaced notes must be handled through authorized registry procedures so that replacement does not create duplicate spendable value.
These procedures ensure that digital GEN and physical Gens represent the same underlying value without allowing the same value to circulate in both forms at the same time.
Note verification
Each physical note uses a dynamic QR code.
The QR code provides access to the note's registered information and history, including:
Denomination.
Serial number.
Design version.
Vault transaction identifier.
Vault-controller signature.
Issuer signature.
Issue date and time.
Place and printer of origin.
ATM signature and scan information.
Last known scan.
Last known condition score.
Note hash representing additional relevant information.
The QR code is a gateway to the note's recorded history; it is not a substitute for cryptographic authorization or the underlying registry.
The Genesis Note Registry maintains the authoritative record of note issuance, custody, redemption, replacement, and transaction history.

6. Commerce, escrow, and arbitration
Genesis includes a native escrow system to protect transactions between buyers and sellers.
Escrow means that funds are held under agreed conditions until the transaction reaches an authorized outcome.
For example:
A buyer places GEN into escrow.
The seller fulfills the order.
The buyer confirms receipt or the applicable completion condition is satisfied.
The escrow releases the funds.
Escrow for online transactions in other currencies
Genesis escrow is intended to support as a settlement and protection mechanism for online transactions priced in currencies other than GEN.
For example, a buyer and seller may agree to a purchase priced in U.S. dollars, euros, or another supported currency.
The transaction can be structured as follows:
The buyer and seller agree on the purchase price and settlement conditions.
The buyer provides the required GEN or other supported settlement asset to the authorized escrow arrangement.
The transaction records the agreed foreign-currency amount and the exchange-rate basis used to calculate the required escrow value.
The seller fulfills the order.
Once the agreed completion conditions are met, escrow authorizes the appropriate settlement.
The seller receives the agreed settlement value through the supported payment or conversion mechanism.
Foreign-currency transactions require a reliable exchange-rate source and a clearly defined settlement method. The escrow record must distinguish the currency in which the purchase is priced from the asset actually held in escrow and the asset ultimately delivered to the seller.
Genesis should not represent a foreign-currency payment as completed until the required settlement has been independently confirmed.
Holding GEN in escrow does not, by itself, execute a bank transfer or guarantee delivery of dollars or euros. 
If a dispute occurs, the transaction can enter its arbitration process.
Arbitration is a state within the escrow process, not a separate competing purchase contract.
The default transaction design will use a two-of-three authorization model. This means that two authorized approvals are required for the relevant transfer or resolution, subject to the specific escrow state and protocol rules.
The objective is to protect both sides of a transaction without requiring buyers and sellers to trust each other personally.

7. The Genesis blockchain and Besu infrastructure
Genesis is intended to operate as an independent, EVM-compatible sovereign blockchain using Hyperledger Besu.
EVM-compatible means that the network supports the Ethereum Virtual Machine execution environment and compatible smart-contract tooling. It does not mean that Genesis is an Ethereum network.
Hyperledger Besu is the blockchain client software used to operate the Genesis network.
QBFT consensus
Genesis uses QBFT, a Byzantine-fault-tolerant consensus protocol.
Consensus is the process by which participating network nodes agree on the order and validity of blocks.
QBFT allows an authorized group of validators to maintain a consistent ledger without requiring energy-intensive proof-of-work mining.
Only authorized active Validator Nodes participate in consensus. Registering as a validator candidate does not automatically grant membership in the active consensus set.
The active validator set is managed through authorized, coordinated network transitions.
Four distinct Besu node roles
Not every node needs to perform the same job. Genesis separates consensus from the infrastructure that helps applications and participants access the network.
Node role
Main responsibility
QBFT consensus participant?
Validator Node
Proposes, validates, and agrees on blocks
Yes
Boot Node
Helps other nodes discover network peers
No
RPC Node
Provides blockchain access to applications and services
No
Observer Node
Independently synchronizes and monitors the chain
No

Validator Nodes
Validator Nodes participate in QBFT consensus and maintain the authoritative blockchain state. They require reliable connectivity, secure key management, and continuous operation.
Boot Nodes
Boot Nodes provide peer discovery. They help other nodes find the network and establish connections. They are important for network connectivity but do not vote on blocks.
RPC Nodes
RPC Nodes provide an application-facing interface to the blockchain.
RPC stands for Remote Procedure Call. In practical terms, it allows a wallet, mobile application, ATM, or other service to ask a blockchain node for information or submit a transaction.
Separating RPC services from consensus nodes improves security, access management, and scalability.
Observer Nodes
Observer Nodes independently synchronize and execute the chain. They can monitor network health, provide redundancy, and support historical or archival access.
They do not participate in QBFT consensus.
Why this separation matters
A network should not require every application user or infrastructure operator to run a consensus validator.
Separating these roles allows Genesis to:
Keep the active consensus group controlled and manageable.
Add RPC capacity as application demand grows.
Provide redundant peer discovery.
Operate independent observers and monitoring services.
Distribute infrastructure responsibilities without giving every server consensus authority.
Registered validator candidates may exceed the active validator count. The active set must remain bounded by the consensus protocol's operational and governance requirements.

8. Smartphone verification: keeping participation accessible
Genesis deliberately preserves a separate participation path for people who do not operate servers.
A smartphone verifier is not a Besu Observer Node and is not a QBFT validator.
A smartphone participant can perform lightweight verification activities without downloading and maintaining the entire blockchain.
This distinction is important: Genesis should not make meaningful participation dependent on owning a server, a powerful computer, or a continuously running node.
Lightweight verifiers can help independently check relevant network information and provide evidence of network activity.
A six-hour heartbeat can provide evidence that a participant's verification service is available. A heartbeat is a readiness signal, however; it is not by itself proof of completed verification work or an automatic entitlement to a reward.
Actual rewards should reflect verified participation and contribution.

9. Participation and worker rewards
Genesis rewards useful contributions to the network.
The combined node allocation is 40% of the worker reward pool, divided between two distinct groups:
20% for Besu infrastructure.
20% for smartphone and lightweight verification.
The remaining worker allocation is:
30% App team.
20% Note team.
10% Arbitrators.
Worker category
Share
Besu infrastructure operators
20%
Smartphone/light verifiers
20%
App team
30%
Note team
20%
Arbitrators
10%
Total
100%

These are proportions of the worker allocation, not percentages of all Genesis issuance.
Besu infrastructure rewards
The 20% infrastructure allocation supports verified service by:
Validator Nodes.
Boot Nodes.
RPC Nodes.
Observer Nodes.
The 20% infrastructure allocation is a shared pool for the different Besu service roles. It is not divided into predetermined equal percentages for Validators, Boot Nodes, RPC Nodes, and Observer Nodes. The internal distribution should reflect verified service contribution, operational requirements, reliability, and network demand. A participant operating multiple roles must not receive duplicate credit for the same underlying service. 
Smartphone verification rewards
The separate 20% verifier allocation protects incentives for ordinary participants.
A smartphone participant should not lose access to meaningful rewards simply because the network adds more professional infrastructure.
Verification rewards are based on eligible, verified contribution. Availability signals can support this determination but should not replace evidence of actual work.
App team
The App team receives 30% of the worker allocation.
Its downstream reward system accounts for verified contributions, application use, and eligible development activity.
Note team
The Note team receives 20% of the worker allocation:
Note team activity
Share of worker allocation
Hardware bounties
10%
Active presence
8%
Maintenance and recycling
2%
Total Note team
20%

Hardware bounties support qualified physical-note and ATM infrastructure. Active-presence rewards recognize verified ongoing service. Maintenance and recycling rewards support the continued operation and upkeep of the physical network.
Arbitrators
Arbitrators receive 10% of the worker allocation.
Successful arbitration awards are distributed among eligible active arbitrators under the applicable reward rules.
If there are no qualifying arbitration awards, the allocation follows the established fallback:
40% to chain maintenance.
30% to the App team.
30% to the Note team.
Unused worker rewards can roll over. A previously reserved reward remains claimable without consuming the following month's allocation a second time.

10. GEN issuance: how new tokens enter circulation
Genesis does not rely on mining rewards or a fixed percentage of token holdings to determine all issuance.
New GEN is minted through authorized protocol mechanisms for eligible citizen/resident claims and verified worker contributions.
The system uses an adoption-based issuance schedule.
Adoption-based issuance
The combined monthly base issuance budget begins at a target rate of 10% of eligible GEN supply and steps down toward 0.1% as adoption increases.
The purpose is to make issuance more generous while the network is small and participation is being established, then progressively reduce the rate as the ecosystem becomes more widely adopted.
The adoption curve is:
$$
r(A)=r_{\min}+\frac{r_{\max}-r_{\min}}{1+A/K}
$$
Where:
(r(A)) is the monthly base issuance rate.
(r_{\max}) is 10%.
(r_{\min}) is 0.1%.
(A) is the effective adoption score.
(K) is an immutable parameter that determines how quickly the curve steps down.
Monthly budget calculation
The monthly base issuance budget is calculated using the eligible GEN supply at the beginning of the applicable 30-day epoch.
In simplified form:
$$
B_m=S_m\times r(A_m)
$$
Where:
(B_m) is the gross monthly base issuance budget.
(S_m) is the eligible GEN supply at the beginning of the epoch.
(r(A_m)) is the adoption-based issuance rate for that epoch.
(A_m) is the effective adoption score.
The base budget is divided equally between citizen/resident issuance and worker issuance. Positive annual ALFRED adjustments are accounted for within the citizen/resident allocation.
The worker TWAP bonus is calculated separately and added to the ordinary worker allocation beginning with the second epoch.
Referral rewards are excluded from the recurring non-referral budget and its eligible-supply calculation.
Physical notes are not counted as additional digital token supply. 
Measuring adoption
Authorized oracle reporters submit one composite adoption score and an evidence hash for each 30-day epoch.
An oracle is a protocol component that records and provides information from outside the blockchain, such as exchange-price observations or verified adoption measurements.
The adoption score is intended to reflect genuine network use, including:
Unique verified identities.
Active state-anchor validators.
Completed merchant and escrow settlements.
Verified physical-note issuance, redemption, and circulation.
Automated pings, raw wallet-address counts, and unverified transaction totals are not sufficient evidence of adoption.
After the required reporter quorum is reached, the effective score is based on the median of the latest three completed epochs. The score is ratcheted upward only, meaning that the effective adoption score cannot decrease. 
If an epoch does not reach the required reporter quorum, the previous effective adoption score is carried forward. An incomplete or unverified reporting period cannot lower the effective score or increase the issuance rate. The median uses the latest three valid epoch scores, including carried-forward scores for epochs that failed quorum.
The curve parameter, reporter quorum, and scoring configuration are protocol parameters established at launch rather than discretionary values that can be changed by an ordinary administrator.
Monthly budget division
The base monthly budget is divided equally:
Allocation
Share
Citizen/resident issuance
50%
Worker issuance
50%

The citizen/resident allocation includes federal and state claims and positive ALFRED adjustments.
The worker allocation funds WorkerSplit and its downstream reward distributors.
The additional worker TWAP allowance is described separately below.

11. The launch bootstrap: four mechanisms, one coordinated accounting system
Genesis uses several temporary launch mechanisms. They serve different purposes and must not be confused with the permanent issuance rules.
A bootstrap is an initial, limited arrangement that helps establish participation and distribute the first tokens before the normal operating model takes over.
There are four related mechanisms:
Citizen/resident claim bootstrap.
Worker reward bootstrap.
Referral bootstrap accounting.
The initial 30-day issuance envelope.
11.1 Initial citizen/resident entitlements
The initial available entitlement is:
Eligibility basis
Initial allocation
Federal citizenship-based allocation
50 GEN
State residence-based allocation
50 GEN
Combined, if eligible for both
100 GEN

Citizenship and residence are independent eligibility bases. A person who qualifies for both can receive the combined 100 GEN. A person who qualifies for only one receives the applicable allocation.
Federal and state claims are tracked separately, but linked wallets share the same identity-wide accounting.
11.2 Citizen/resident bootstrap limits
The initial bootstrap uses these limits:
Rule
Limit
Daily withdrawal allowance
100 GEN per identity
Successful unique claimant threshold
100 identities
Aggregate citizen/resident bootstrap ceiling
20,000 GEN
Initial claim entitlement
Up to 100 GEN per identity, subject to eligibility

The bootstrap claimant counter counts unique eligible identities, not the number of withdrawal transactions.
An identity is counted once after its first successful claim. Linking additional wallets does not create additional claimant slots.
The citizen/resident bootstrap ends when either:
100 unique eligible identities have successfully claimed; or
The aggregate citizen/resident bootstrap ceiling of 20,000 GEN has been reached.
The daily 100 GEN limit is an identity-wide limit shared across federal and state withdrawals. It is not a recurring daily entitlement.
11.3 The one-time worker bootstrap
The worker bootstrap is a separate one-time allocation of 10,000 GEN.
Worker category
Bootstrap allocation
Besu infrastructure
2,000 GEN
Smartphone verifiers
2,000 GEN
App team
3,000 GEN
Note team
2,000 GEN
Arbitrators
1,000 GEN
Total
10,000 GEN

This uses the same 20/20/30/20/10 proportions as the ordinary worker allocation.
The worker bootstrap is included in the initial worker budget. It is not an additional issuance on top of the monthly budget.
The App and Note allocations are funded through their dedicated reward distributors. Infrastructure, smartphone verifier, and arbitrator allocations are reserved for eligible participants and subsequent distribution.
11.4 The initial 30-day issuance envelope
The first 30-day epoch uses a fixed 30,000 GEN total initial issuance envelope. This envelope includes all bootstrap issuance, including citizen/resident claims, worker bootstrap distributions, and referral rewards. Referral rewards are not an additional allowance outside the initial envelope.
Initial allocation
Amount
Citizen/resident base allocation
15,000 GEN
Worker base allocation
15,000 GEN
Total
30,000 GEN

The 15,000 GEN worker allocation is initially accounted for as follows:
Worker allocation use
Amount
One-time worker bootstrap
10,000 GEN
Flexible ordinary worker allocation
5,000 GEN
Total
15,000 GEN

The citizen/resident side may use up to 5,000 GEN of unused ordinary worker allocation during bootstrap.
This creates a possible citizen/resident allocation of 20,000 GEN while preserving the 10,000 GEN worker bootstrap reserve.
If the citizen/resident side does not need the flexible 5,000 GEN, it remains available for ordinary worker rewards.
The initial envelope counts all bootstrap mints, including referral rewards. It must not be treated as 30,000 GEN plus an additional referral allowance.
The initial epoch does not receive a worker TWAP bonus.
11.5 Referral rewards
Referral rewards encourage participants to introduce new eligible users.
A referral reward is triggered when a claimant receives more than 40 GEN directly. Referral rewards can extend through three levels.
Referrer's cumulative rewards
Level 1
Level 2
Level 3
First 30 GEN earned
3 GEN
2 GEN
1 GEN
Next 30 GEN earned
2 GEN
1 GEN
—
Next 40 GEN earned
1 GEN
—
—

The maximum cumulative referral reward is 100 GEN per referrer identity.
Referral accounting is identity-wide, not wallet-wide. The payout goes to the exact parent wallet designated by the referring identity.
During the initial bootstrap, referral awards count against the 20,000 GEN citizen/resident bootstrap ceiling and the 30,000 GEN total initial issuance envelope.
Bootstrap referral rewards are charged to the citizen/resident bootstrap accounting. They count toward both the 20,000 GEN citizen/resident ceiling and the 30,000 GEN total initial issuance envelope.
Referral recipients do not count as additional unique claimant identities merely because they receive referral rewards. The 100-identity counter advances only when a unique eligible identity completes its qualifying direct claim.
Referral awards triggered by a qualifying claim must be accounted for as part of the same bootstrap transaction. Referral processing cannot bypass either bootstrap ceiling by being executed separately.
After the initial bootstrap, referral rewards are separately accounted for and excluded from the recurring monthly non-referral budget and its eligible-supply calculation.
11.6 After the initial epoch
Beginning with the second 30-day epoch:
The one-time 10,000 GEN worker bootstrap is not repeated.
The adoption-based monthly issuance schedule applies.
The base budget is divided 50/50 between citizen/resident and worker allocations.
The worker allocation receives its TWAP-based bonus.
The citizen/resident daily allowance continues under its normal identity-wide calculation.
The temporary 100-identity and 20,000 GEN bootstrap limits no longer apply.
Referral rewards continue under their separate rules.

12. Citizen and resident issuance after launch
The citizen/resident allocation is intended to provide an ongoing, rules-based issuance mechanism.
Federal and state allocations remain distinct.
A U.S. citizen may qualify for the federal allocation. A resident may qualify for the applicable state allocation. A person who qualifies under both bases may receive both, subject to the applicable rules.
Annual ALFRED adjustments
ALFRED is the Federal Reserve Bank of St. Louis's data platform for economic and fiscal information.
Genesis uses official federal and state fiscal-receipts data to adjust unclaimed available balances annually.
Beginning July 1, 2027, and on succeeding January 1 dates, the available balance is adjusted according to the prescribed fiscal-receipts ratios.
The calculation uses the specified fiscal-year data and lag, applying the relevant ratio to the prior available balance. Federal and state calculations are separate.
The annual entitlement adjustment rules are immutable protocol policy. They cannot be changed through an ordinary Genesis Improvement Proposal.
ALFRED vault deposits
The ALFRED vault is separate from the annual adjustment of original unclaimed citizen/resident entitlements.
GEN deposited into the vault is held in individually accounted lots. Federal and state deposits remain separately identifiable even though they are managed through the same vault system.
Each deposit is subject to a 365-day lock. The maximum outstanding principal is 500 GEN per stable Genesis identity, combined across federal and state deposits.
Ordinary GEN deposited into the vault is not automatically adjusted. Positive ALFRED adjustments may increase the applicable vault balance under the prescribed rules; reductions do not confiscate previously deposited principal.
When principal is withdrawn after the applicable lock, the deposited GEN is returned. This is a return of existing GEN, not a new citizen/resident allocation. Withdrawal also restores the identity's available deposit capacity.
Daily withdrawal allowance
Citizen/resident claims have a separate daily allowance.
The allowance is:
Identity-wide across linked wallets.
Shared between federal and state withdrawals.
Adjusted using prior withdrawal activity.
Increased proportionally by the oracle's TWAP multiplier outside bootstrap.
The daily withdrawal target is recalculated using the preceding day's withdrawal activity. Eligible withdrawals during a given UTC day use the same applicable per-withdrawal target.
This is a pacing mechanism, not an individual daily hard cap or an aggregate daily eligibility ceiling. Valid citizen/resident claims are not rejected solely because aggregate issuance exceeds the daily target.
Excess withdrawal activity is measured and incorporated into the following day's calculation through the rolling adjustment mechanism.
The TWAP multiplier changes how quickly a person may withdraw an available entitlement. It does not increase the person's annual entitlement or the citizen/resident share of the monthly base budget.
Monthly allocation is a target, not an eligibility cap
The citizen/resident allocation is a budget target, not a hard limit on otherwise-valid claims.
Eligible citizens and residents are not denied claims merely because the monthly allocation has been exhausted.
Claims first use the citizen/resident allocation. They may then use unused ordinary worker allocation, up to the amount available for borrowing.
If valid citizen/resident issuance exceeds the combined available budget, the excess is recorded as budget debt.
That debt is deducted from subsequent monthly budget capacity and carries forward until repaid.
Worker rewards, by contrast, cannot spend budget that has already been borrowed by citizen/resident issuance.

13. TWAP: how GEN value affects issuance
TWAP stands for Time-Weighted Average Price.
It is a way of measuring an asset's average price over a period while accounting for how long each observed price was in effect.
Genesis uses its oracle's 24-hour price TWAP and a separate 30-day comparison to calculate a multiplier.
The 30-day multiplier is based on the square root of the increase in time-weighted GEN exchange value.
For example, if the 30-day time-weighted value doubles, the multiplier is approximately the square root of two, rather than two.
The multiplier:
Has a minimum of 1.0.
Has a maximum of 2.0.
Returns to 1.0 when the required observations are unavailable or stale.
Uses the required consecutive daily TWAP checkpoints.
The worker TWAP bonus increases the worker allocation without changing the relative proportions of the five worker categories. The bonus is not available for citizen/resident borrowing. 
Citizen/resident effect
Outside bootstrap, the TWAP multiplier increases the identity-wide daily withdrawal allowance proportionally.
It does not create additional annual entitlement.
Worker effect
Beginning with the second epoch, the TWAP multiplier increases worker mint capacity proportionally.
The category proportions remain unchanged:
20% infrastructure.
20% smartphone verifiers.
30% App team.
20% Note team.
10% arbitrators.
The TWAP-created worker bonus is not available for citizen/resident borrowing.
Budget and debt accounting
The worker TWAP bonus is included in total authorized non-referral issuance accounting.
Budget debt is calculated against total authorized issuance, including the worker TWAP bonus, rather than only against the base adoption budget.
This ensures that the multiplier does not become an unaccounted-for exception to issuance accounting.

14. The monthly issuance budget and debt
Genesis uses a shared budget authority to coordinate non-referral issuance.
The intended GenesisIssuanceBudget component maintains the monthly accounting for:
Eligible GEN supply.
Adoption-based base budget.
Citizen/resident allocation.
Worker allocation.
Worker TWAP bonus.
Reserved worker rewards.
Excess issuance and carried debt.
Why a shared budget matters
Without shared accounting, separate contracts could each appear to stay within their own limits while collectively issuing more GEN than the protocol intended.
A shared budget authority gives the system one consistent view of authorized issuance.
Debt mechanism
Citizen/resident claims remain available when valid entitlements exceed the budget target. Excess issuance becomes debt against future budget capacity.
In simplified form:
$$
D_{m+1}=\max(0,\ D_m+I_m-B_m)
$$
Where:
Dm is the outstanding budget debt carried into month m.
Im is actual non-referral issuance during month m.
Bm is the gross authorized budget for month m, including the worker TWAP bonus.
The following month's available budget is reduced by outstanding debt. If debt exceeds the next month's gross budget, available capacity remains zero and the unpaid debt carries forward.
Previously reserved worker rewards remain claimable. A claim of an already-reserved reward must not consume the next month's budget again.

15. Governance: how Genesis changes are authorized
Genesis uses Genesis Improvement Proposals, or GIPs, to govern protocol changes.
A GIP is a documented proposal describing a change to Genesis. It provides a reviewable record of what is proposed, why it is needed, how it affects the protocol, and how it will be implemented.
GIPs use six tracks:
Track
Subject
A
Authentication
C
Core protocol
I
Interface
K
Knowledge
O
Oracle
P
Process

Proposals are introduced through Git pull requests and undergo a formal review and peer-audit process.
The GIP lifecycle consists of:
Review — 7 days: The proposal is made available for examination, discussion, and technical review.
Last Call — 28 days: The proposal enters its final public review and voting period.
Staged: An approved proposal is prepared for authorized implementation.
Implemented: The approved change is executed through the authorized upgrade process and recorded in the protocol's implementation history.
The proposal's specification hash and implementation record provide an auditable connection between approval and execution.
The genesis block and each subsequent protocol iteration commit a hash and URI for the relevant GIP and its recorded implementation text.
A hash is a cryptographic fingerprint of a document. It allows participants to verify that the referenced proposal has not been silently changed.
BTC Ordinals may be used to publish GIP records. Publication may be funded by any party; consensus relies on the committed content hash, not on the continued availability of an Ordinals service.
Governance activation
The GIP process becomes active only after all three of the following conditions have been satisfied:
Digital participation: At least one qualifying digital participation signal has been recorded in each of at least 30 distinct U.S. states.
ATM participation: At least one qualifying ATM participation signal has been recorded in each of at least 10 distinct U.S. states.
Governance readiness: The required governance signals have been enabled and are available for verification by the protocol.
A qualifying participation signal must be generated by an authorized, verifiable activity recognized by the Genesis protocol. Merely registering a wallet, node, ATM, or application does not count as participation.
The digital and ATM requirements are measured independently. A state may satisfy both requirements, but activity in one state cannot be counted as activity in another.
Until all three conditions are satisfied, the GIP proposal and voting process remains inactive. Once activated, governance operates under the voting weights, approval threshold, and constitutional restrictions described below.
Governance voting weights
The canonical governance model uses the following voting groups:
Group
Governance weight
Verifiers
15%
Validators
15%
ATM operators
15%
Note team
15%
App team
15%
ATM customers
25%
Total
100%

Customer signals are based on verified unique customer votes at ATMs, with negative votes offsetting positive support.
$$
\text{Customer support}=
\frac{\max(\text{customerYes}-\text{customerNo},0)}
{\text{customerYes}+\text{customerNo}}
$$
If there are no customer votes, the customer support ratio is zero. 
This is applied within the 25% customer voting bloc. The overall approval threshold remains 5,001 basis points.
Implementation requires more than 50% total positive signals under the established voting calculation.
These are governance voting weights. They are not worker reward percentages.
Constitutional immutability
The Genesis block establishes the constitutional foundation of the protocol.
After launch, code changes are subject to the GIP process and the authorized upgrade mechanism. An owner or administrator is not independently empowered to rewrite constitutional monetary policy.
In particular, issuance caps and the annual ALFRED eligibility and adjustment rules are intended to remain immutable and outside ordinary GIP amendment authority.

16. Canonical contract architecture
Genesis is built from independently responsible contracts.
A smart contract is software stored and executed by the blockchain. It enforces rules such as who may issue tokens, how escrow is released, and how rewards are distributed.
The following list describes the intended canonical boundaries. Some components and interfaces are still subject to implementation, integration, and testing; their appearance here is not a claim that every proposed feature is already deployed.
Contract
Responsibility
GenesisToken
GEN token ledger, transfers, and restricted mint authorization
GenesisIssuanceBudget
Shared monthly non-referral issuance accounting, budget debt, allocations, TWAP bonus, and worker reservations
GenesisIssuance
Federal/state claims, annual entitlement adjustments, daily withdrawal allowances, and referral accounting
GenesisIdentityRegistry
Stable identities, credentials, wallet links, and identity-based authorization
GenesisALFREDVault
Locked federal/state deposits and annual balance adjustments
GenesisOracle
Price observations, TWAP, adoption measurements, and ALFRED ratios
WorkerSplit
Worker allocation, category-level rewards, and rollover accounting
AppTeamRewardDistributor
App-team reward distribution based on verified contribution and use
NoteTeamRewardDistributor
Note-team hardware, presence, and maintenance/recycling rewards
GenesisGovernance
GIP proposals, voting, and resolution status
GenesisUpgradeAuthority
Authorized protocol amendment and upgrade execution
GenesisEscrow
Purchase escrow, settlement, and arbitration state transitions
GenesisValidatorRegistry
Validator, verifier, ATM, arbitration, geography, and hardware-attestation records
GenesisNoteRegistry
Physical-note metadata, serials, vault history, replacement, and transaction records
AppTeamDAO
App-team governance and contributor coordination
NoteTeamDAO
Note-team governance and contributor coordination

Additional design principles
GenesisToken
The token contract is the ledger and mint-authorization boundary. Budgeted issuance and referral issuance must use distinct authorized paths so referral issuance cannot bypass the non-referral budget.
GenesisIssuanceBudget
This is a separate budget authority, not a replacement for GenesisIssuance or WorkerSplit.
GenesisIssuance
This contract manages identity-based federal and state claims, referral relationships, and claim accounting. It does not independently determine the entire network's worker reward budget.
GenesisIdentityRegistry
Identity is keyed to a stable Genesis identity, not a wallet address. Multiple linked wallets must not create duplicate identity-based entitlements.
GenesisOracle
The oracle authenticates and records authorized observations and evidence commitments. External identity, firmware, and other proof systems retain their own verification responsibilities; the oracle does not replace those systems.
WorkerSplit
The worker allocation is shared across the worker categories. Verified activity determines individual rewards, while the monthly budget determines the maximum distributable amount.
Specialist reward distributors
The App and Note reward distributors remain independent. They receive their respective worker allocations and apply their own verified contribution and activity rules.
GenesisEscrow
Arbitration is a state path of escrow. It is not a second purchase contract.
Governance and upgrade authority
Governance approves protocol changes through the GIP process. The upgrade authority enforces the corresponding authorization. Neither should become an unrestricted administrative mint or policy override.
Additional contracts and interfaces must remain aligned with these boundaries. They should not duplicate or silently absorb the responsibilities of established canonical components.

17. Privacy, security, and operational principles
Genesis is designed around several principles:
Identity-wide accounting: Eligibility and claim limits are keyed to stable identity, not individual wallets.
Minimal disclosure: A proof should reveal only the information required for the relevant action.
No raw biometrics on-chain: Biometric information must not be exposed as ordinary blockchain data.
Restricted issuance: Only authorized protocol components may mint GEN.
Independent accounting: Identity, issuance, escrow, governance, and rewards retain separate responsibilities.
Verified rewards: Registration and heartbeat signals alone do not establish entitlement to rewards.
No duplicate budget charges: Previously reserved rewards must not be charged again when claimed.
Auditable changes: Protocol amendments must be traceable to their approved GIPs and committed content hashes.
Consensus separation: RPC, Boot, and Observer services do not gain QBFT authority merely by operating infrastructure.
Physical/digital reconciliation: Authorized physical notes must be accounted for against their digital backing and redemption status.
These principles are intended to make Genesis understandable and usable without sacrificing the security of its underlying accounting and authorization systems.

18. Repository and development
The Genesis source repository is:
GitHub — 100000s/Genesis
The contract modules are maintained under:
Genesis contracts source
The project also maintains a Radicle repository as a peer-to-peer source distribution and censorship-resistance reference.
Radicle repository
View README and specifications
Clone using the Radicle CLI:
rad clone rad:z4D6FckiiFbhedL2GPjYVopgAmkkn
For production use, contributors should verify the authoritative repository state, commit history, GIP records, and release integrity before building or operating protocol components.
Development principles
Preserve independent contract responsibilities.
Review source changes before deployment.
Run the relevant automated tests before integration.
Verify contract authorization and mint boundaries.
Test budget accounting across all issuance paths.
Test linked-wallet and identity-wide behavior.
Test worker reward reservations and rollover.
Do not treat an untested specification as a deployed capability.

19. The broader objective
Genesis is intended to connect digital commerce, physical currency, privacy-preserving identity, and meaningful participation in a single open ecosystem.
A person with a smartphone should be able to contribute without operating a server. A business should be able to accept digital or physical GEN. A buyer should have access to escrow protection. A qualified participant should be able to prove eligibility without exposing unrelated personal information. Infrastructure operators should be rewarded for maintaining the network, without crowding out ordinary participants.
The objective is not merely to create another cryptocurrency.
It is to build a practical, accessible, and independently governed economic network in which people can participate, transact, verify, and contribute—whether they operate a server, use a smartphone, run a business, or simply hold physical Gens.

