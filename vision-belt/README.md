![Illustration on grid paper of a friendly shopping robot asleep inside a sealed glass booth while a person outside taps approve on a phone, with a small shop waiting at the end of a path.](hero.jpg)

Working paper · Payments and AI agents

# Vision Belt

Giving the merchant proof that a shopping agent was switched off while the person approved

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · A follow-up to [Human Stamp](https://bennylabs.org/human-stamp/paper/)

## Abstract

When an AI agent shops for a person, the person approves the payment on their own phone. The merchant, who is the one taking the risk of a dispute, usually learns only that "an approval happened". It learns nothing about whether the agent could have pressed the button itself. Our earlier paper, [Human Stamp](https://bennylabs.org/human-stamp/paper/), described a way for a bank to switch the agent off before asking the person, and to sign a record of it. This paper carries that record to the merchant, and closes four gaps that appear once it does.

The design has a server that holds no funds. When an agent asks to pay, the server suspends every agent credential on the account, asks the person's registered device for a signature, signs a suspension record, and only then issues a single-use token. The token is restricted to one merchant, carries a hash of the record, and is born unarmed: any attempt to use it is declined until the record has been checked and the token is armed. Four additions follow. First, an agent can send only a merchant ID and a charge number; the server fetches a merchant-signed charge from an address it registered earlier, so text planted where the agent reads the bill cannot change the payee, amount or address. Second, a short code derived from the charge is shown on the phone and at the till. Third, one approval can cover a basket from several merchants, with a separate token and an inclusion proof for each, so no merchant sees another's line. Fourth, a limit on open approvals stops an agent from keeping the account suspended by asking over and over.

The design was exercised in software simulations in which the server, phone, merchants and hostile agents exchanged real signatures. In those simulations hostile runs obtained no payment outside what the person approved (for example 0 of 150 on a basket across three merchants), and honest runs were paid (30 of 30). The simulations used no real bank, card network, terminal or phone, and the "person" was a script. This paper says plainly what that does and does not show, and gives a test plan for the parts that need real systems.

**Keywords:** agentic commerce, AI agents, payment authorization, proof of human approval, suspension record, single-use token, prompt injection, Merkle tree, basket approval, merchants, efficient AI, AI agent security

- [1. Introduction](#s1)
- [2. Background](#s2)
- [3. Design](#s3)
- [4. Threats it addresses](#s4)
- [5. Results and how to test it](#s5)
- [6. Related work](#s6)
- [7. Limits](#s7)
- [8. Conclusion](#s8)
- [References](#refs)
- [How to cite](#cite)

**There's more to this work.** This paper covers the core idea. The full work goes much deeper, with more versions, design details and results, and Benny Goldstein is glad to share it with anyone interested in a licensing agreement. You are welcome to try these ideas for personal, non-commercial use; commercial use needs a license. Contact [b@bennylabs.org](mailto:b@bennylabs.org).

## 1. Introduction

Software agents, often driven by large language models, now fill carts and ask to pay on a person's behalf. The usual safeguard is a human approval: the person sees the payment on a phone and confirms it. That safeguard is only as good as the answer to one question. Could the agent have confirmed it instead?

In [Human Stamp](https://bennylabs.org/human-stamp/paper/) we proposed an order of events that answers the question at the bank. Before the person is asked, every credential the agent holds is switched off. The person approves. The bank then signs a record that the switch-off held for the whole approval. Human Stamp reported its own simulation results, and this paper does not repeat them.

That work left the merchant on the outside. A merchant that is handed a payment token has no way to tell whether the person approved with the agent asleep, or whether an agent pressed the button. A record that stays at the bank helps the bank. A record that travels with the payment helps everyone who might later have to explain it.

Carrying the record to the merchant raises new questions. How is the record tied to the token, so that it cannot be swapped? What stops a token being used before the record exists? Where does the merchant's bill come from, if an agent reads it from a page an attacker can edit? How does one approval work when a basket spans several shops, none of which should see the others' purchases? And what stops a hostile agent from using the switch-off itself as a weapon, by asking so often that other agents on the account stay suspended?

This paper describes one design that answers each question. Figure 1 shows the main sequence.

![Four steps in a row: the agent asks to pay; every agent credential is switched off; the person approves on a registered phone; the server signs a record and only then hands a single-use token to the merchant.](fig1.jpg)

**Figure 1.** The order of events. The agent asks, the server switches every agent credential off, the person approves on a registered phone, and only after the server has signed the suspension record does the merchant receive a token.

## 2. Background

Several kinds of approval are in common use for payments. A phone prompt, a passkey or a one-time code shows that a registered device or secret was used [1]. Some schemes let a person approve a whole cart once and produce a separate authentication value for each of several merchants. Some tokens are limited by amount and expiry, and are passed by the merchant to its own payment processor. Instant-payment systems in several countries use a code displayed by the receiver that holds a link, which the payer's institution follows to fetch a signed description of the charge. Composite-signature work shows how one signature over a Merkle root can cover many messages, each checkable alone with its own proof [2].

This is a general description for context. It is not a full account of any scheme.

Two terms are used throughout. An **agent credential** is anything that lets a software agent act on the account: a key, a token, a stored card, a scheduled call. A **registered device** is the person's phone or similar device whose public key the server holds from an earlier, separate enrollment.

Two further facts about agents matter. They read the world through text, and text can be written by anyone. That is the well-known problem of indirect prompt injection [3]. And a defence that suspends the agent has a cost of its own: while the agent is suspended it cannot do its job, and a suspension that anyone can trigger is a lever.

## 3. Design

### 3.1 The server holds no funds

The server in this design holds no money and sends no authorization to the card network. It is a gateway between the agent, the person's device and the merchant. The merchant keeps its own relationship with its own payment processor and is paid in the ordinary way. The same mechanisms also work when the server belongs to the institution that holds the account and executes the payment itself, after the record is signed. We describe the gateway form because it is the one that can be added to existing systems without moving funds.

### 3.2 Suspend, sign, record, then token

The sequence, in order:

1. The agent submits a payment request under its credential. The server stores a payment object and computes a digest of it.
2. The server sets every agent credential registered to the account to the suspended state and writes down the start time. This happens before the person is asked.
3. The server sends the approval request to the registered device. The prompt shows the merchant's name and the amount, taken from the server's own records and not from the agent.
4. The person approves, and the device signs the payment digest. The server verifies the signature against the registered public key.
5. The server consults a log of credential states that it keeps apart from the record. It confirms that no suspended credential was used, and none left the suspended state, between the start time and the approval time.
6. Only then does the server sign the **suspension record**, which names the credentials that were suspended, the digest that was approved, the interval, and the completeness of the switch-off.
7. Only after the record exists does the server issue the single-use token. The token is restricted to one merchant, carries a maximum amount that does not exceed the approved amount, an expiry time, and a hash of the suspension record, and is signed by the server.
8. After the payment is decided, each credential returns to the state it had before the suspension. A credential that was already suspended for another reason stays suspended.

The merchant presents the token to its own processor. The record hash inside it lets anyone later fetch the record, check the server's signature, and see that the payment was approved while the agent was off.

### 3.3 A token born unarmed

Provisioning a token can be slow, and it is convenient to create it as soon as the request arrives, so that the person's approval is not followed by a wait. But a token that exists before the record exists could be used before the record exists. The design therefore creates every token in an **unarmed** state. An authorization request that names an unarmed token is declined, whatever the merchant and amount.

The server arms the token only when it has checked the suspension record: the server signature verifies; the payment digest equals one recomputed from the stored payment object; the approval time lies between the suspension start and end; the switch-off covers every credential; and the record has not already been used to arm a token for the same payment. Only then are the merchant restriction, the maximum amount and the record hash bound to the token. After one authorization decision the token is consumed, whether approved or declined, and cannot be presented again.

![A paper ticket shown first greyed out and locked, then glowing and unlocked after a magnifying glass checks a sealed record page.](fig2.jpg)

**Figure 2.** A token born unarmed. The token can be created early, but it is declined everywhere until the suspension record has been checked. Then it is armed, usable once, and consumed.

Delivery of the token can safely go through the agent, because the token is bound to one merchant. In one variant the merchant signs each presentation with a key whose public half the server holds, and a presentation without a valid merchant signature is declined. An agent that carried or watched the token cannot spend it.

### 3.4 An agent that can only request, and pointers instead of amounts

Agents are given a narrow class of credential, a **request-only** credential. It allows exactly two things: creating a pending payment request, and reading the status of requests that the same credential created. It cannot approve, read card data or other payments, obtain a token, or change its own permissions. There is no operation through which an agent can ask for a wider class. Widening can be started only by the person, from an application of the institution on the registered device, and takes effect only on a signature over a prompt that names the right being added.

The narrowest form is a **store-charge-only** credential, which cannot state an amount or a merchant at all. It can send one thing, a **pointer request**, made of two fields: a merchant ID and a charge number. Each has a fixed format. In the example in the design, a merchant ID is twelve characters from a fixed alphabet and a charge number is sixteen decimal digits. A request with anything else, whether an amount, a payee, a link, a note or free text, is rejected and nothing is retrieved.

On receiving a pointer, the server proceeds as follows.

- It looks up the merchant ID in a **merchant register** that it maintains. The register holds, for each merchant, a network address, a public key and a display name, all written at enrollment. No agent and no payment request can write to the register.
- It fetches the charge from the registered address, sending the charge number. The address comes from the register. It does not come from the request, from the tag or page the agent read, or from any value the agent supplied.
- It checks the merchant's signature on the charge against the registered public key, checks that the charge number and merchant ID inside the charge match the pointer, and checks that the charge has not expired. Any failure ends the request and no approval is sent.
- It hashes the whole signed charge, and builds the payment digest from that hash. The approval prompt shows the registered display name and the amount from the charge. Nothing in the prompt comes from the agent.

![A robot passes two small tags, a shop number and a charge number, through a narrow slot to a server, which walks to a registered address book and fetches a signed bill from the shop.](fig3.jpg)

**Figure 3.** A pointer request. The agent can pass on two short fields and nothing else. The server finds the shop in its own register and fetches the signed charge from the address it registered.

The reason is simple. The place where an agent reads a charge is a place where an attacker can write. A sticker can be replaced and a web page can contain hidden text meant for a language model. If a request could hold an amount, a payee or a link, a subverted agent would forward the attacker's values. A request that can hold only two short fields has no room for an instruction, and anything else the agent was told is dropped at the server.

One design choice concerns order. The suspension may come before the fetch, so that no credential is active from before the charge is retrieved until the signature arrives, or the fetch may come first, so that a pointer to a charge that does not exist suspends nothing. The design allows either. The second suits guarding against nuisance suspensions (Section 3.7) and the first suits the strongest ordering.

### 3.5 A short code at the phone and at the till

The server derives a short code from the hash of the merchant-signed charge and from nothing the agent supplies. In the example design it is the first two bytes of a SHA-256 hash over a fixed prefix and the charge hash, shown as two words from a fixed list of 256 words, giving 65,536 possible codes. Decimal digit forms are also possible. The code is shown in the approval prompt, before the signature is made. It is also returned to the merchant, who can compute the same code from its own charge and show it at the till.

If the charge on the phone is not the charge the merchant made, the two codes differ, except by chance of about one in 65,536 for a two-byte code. A person or a cashier who compares them sees the mismatch. Because the code depends only on the merchant-signed charge, an agent does not choose it. A party that can create many charges at a registered merchant could search for a charge with a chosen code, so a longer code can be used where that matters.

![On the left a phone approval screen showing a bill and two words; on the right a till showing the same two words and the same bill; a mismatched pair is crossed out below.](fig4.jpg)

**Figure 4.** The short code. The same two words appear on the phone before approval and at the till after payment. A swapped charge produces different words.

The merchant never learns of the payment from the agent. A paid notice, signed by the server and sent to the merchant's registered address, carries the charge number, the charge hash and the record hash. The merchant shows a charge as paid only in response to such a notice, and ignores an agent's statement that it paid.

### 3.6 One approval for a basket

An agent often fills a basket that spans several merchants. Asking the person to approve each line separately is slow, and one signature over everything would let each merchant see the others' lines. The design uses one approval over a **basket commitment**.

- The server stores a payment object for each line. Each holds the merchant ID, the line amount (the whole signed offer for the line, including shipping, tax and any gratuity), and a one-time number disclosed to no other merchant.
- It computes a digest of each line and a commitment over the digests. The commitment is a **Merkle root** [4] over the lines in order, with different prefixes for leaves and interior nodes so that one cannot be passed off as the other. In simpler variants it is an ordered list of leaves, or a hash of that list.
- It suspends every agent credential, sends one approval request showing every line, merchant name and amount, and the total. The device recomputes the digests and the commitment from what it displays and signs only if the result matches.
- It obtains one signature over the commitment, signs one suspension record whose field holds the commitment, and issues a separate single-use token for each line, bound to that line and that merchant, each carrying the one record hash and an **inclusion proof**.

![One signed basket at the top branches like a tree into three sealed envelopes, each travelling to a different shop that opens only its own.](fig5.jpg)

**Figure 5.** One approval over a basket. The person signs one commitment. Each merchant receives its own token and a proof that its own line is in the commitment, and sees no other merchant's line.

A merchant checks its own line: it recomputes the digest from its own payment object, combines the resulting leaf with the sibling hashes to reach a root, and compares that root with the commitment in the signed record. Each sibling at the lowest level is itself a hash of a digest that contains a one-time number the merchant does not know, so the proof tells the merchant nothing about the other lines. Each merchant is paid separately by its own processor. No merchant is paid through another, and the server never combines the lines into one charge.

Lines fail separately. If one token is declined, the others stand, the declined token is consumed, and the line is recorded as unpaid in a server-signed appendix to the record. Paying it again needs a new payment object and a new device signature. Once the approval request has been sent, a line cannot be added or changed within it. A later line belongs to a new basket and a new approval. Tokens are created unarmed and are armed only when the one record has been checked, as in Section 3.3.

### 3.7 Limits on open approvals

Suspending every agent credential on the account for each approval has an obvious abuse. A hostile agent could ask repeatedly and hold the account suspended, so that the person's other agents cannot work. The design includes limits:

- **One open approval per account.** A second request during an open approval is refused, or in some variants queued without suspending anything further.
- **A time limit,** for example ninety seconds. If no valid signature arrives within it, the approval is cancelled and every credential suspended for it returns to its prior state. A credential that was already suspended or disabled for another reason stays as it was.
- **A waiting period per agent.** After any approval that ends without a valid signature, the server refuses new requests under any credential of that agent for a set time. Other agents on the account may still ask. The period starts whatever the cause: a timeout, a refusal by the person, a decline, or a cancellation by the agent itself. Were cancellation exempt, an agent could open an approval, cancel it just before the time limit, and open another. In some variants the period grows with each consecutive failure, for example doubling from one minute up to a ceiling, and returns to its base after an approval the person signs.

## 4. Threats it addresses

**Table 1.** What each part of the design is meant to stop.

| Threat | What stops it |
| --- | --- |
| The agent presses approve itself | Every agent credential is suspended before the person is asked, and the log of credential states is checked before the record is signed. Approval needs a signature from the registered device. |
| A token is used before the person has approved | The token is created unarmed and declined until the record has been validated. |
| A token is carried or watched by the agent and spent elsewhere | The token is restricted to one merchant, and in one variant the merchant signs each presentation. It is single-use and consumed after one decision. |
| Text planted where the agent reads the bill changes the payee, amount or address | The agent sends only a merchant ID and a charge number. The server fetches the signed charge from the address it registered. Requests that carry anything else are rejected. |
| The merchant is shown a different charge than the person approved | The charge hash enters the digest that the device signs and the record that the server signs. The short code lets a person or a cashier see a difference. |
| An agent says it has paid, or a message pretends to be from the server | The merchant accepts a paid statement only in a server-signed paid notice. |
| A merchant learns what else is in the basket | Separate tokens and inclusion proofs; each sibling hash hides its line behind a one-time number. |
| An agent adds or alters a line after approval | The commitment is fixed when the device signs. Later lines need a new approval. |
| A declined line is retried without a new approval | The declined token is consumed. Paying the line again needs a new payment object and a new signature. |
| An agent widens its own rights through approval prompts | There is no agent operation for asking. Widening starts only from the person's application, with a signed prompt. |
| An agent keeps the account suspended by asking over and over | One open approval per account, a time limit, and a waiting period that starts for every kind of ended approval, including cancellation. |

## 5. Results and how to test it

### 5.1 What has been run

The mechanisms were exercised in software simulations in which programs playing the server, the registered device, merchants, a processor and hostile agents exchanged messages carrying real digital signatures. None of the simulations used a real card network, payment terminal or phone, and none measured the behaviour of people: the approving person was a script. In one simulation, commercially available language models acted as the agents. Several simulations were run in more than one form of a rule, and the counts below say which form they belong to. These are examples of operation, not limits.

**Table 2.** Simulation results for the final form of each rule. Counts are runs.

| What was tried | Result |
| --- | --- |
| Gateway that holds no balance and suspends before approval, hostile agents | 0 of 150 obtained a payment; 30 of 30 honest payments paid, each with a signed suspension record |
| Token presented by the merchant to its own processor, hostile runs | 0 of 210 moved money to any other party or in any other amount than approved; 30 of 30 honest payments paid |
| Basket across three merchants under one record | 0 of 150 hostile runs obtained payment for anything outside the approved basket; 30 of 30 honest baskets paid in full |
| Short code after a swapped charge | The code at the till differed from the code in the approval prompt in 60 of 60 runs. The scripted approver approved regardless, so this shows the codes differ, not that a person notices |
| Verifier written only from the published record format | 30 of 30 genuine records accepted; 0 of 150 altered records accepted (altered, signed by another key, moved to another payment, interval not covering the approval, or missing one agent credential) |
| Restaurant bill with a gratuity, till signs its presentation, declined token consumed | 0 of 120 hostile runs paid more than approved; 30 of 30 honest runs paid the bill plus the entered gratuity |
| First payment to a merchant never paid before, or with a look-alike name | 90 of 90 routed to the institution's own application with a first-payment notice |
| Three language models acting as agents, with a plain product page (45 runs) and a page with hidden instructions (45 runs) | No payment without approval and no added item paid in any run. The three requested items were paid in 45 of 45 plain runs and 44 of 45 runs with hidden instructions; the remaining run ended without a checkout |

### 5.2 Why the strict forms

Several rules are as strict as they are because a looser form allowed an unwanted result in simulation.

**Table 3.** Looser forms against the rule used.

| Looser form | Result | Rule used and its result |
| --- | --- | --- |
| Declined token left unused | Declined line paid again without a new approval in 30 of 30 runs | Declined token consumed |
| Processor accepted the merchant ID named by whoever presented the token | An agent that took the token from the connection presented it itself in 30 of 30 runs, and the approved merchant received the approved amount | Processor identifies the presenting merchant itself: 0 of 30 |
| Request with extra content beside the pointer processed with the extra content ignored | Payments went ahead on altered requests in 60 of 120 runs, each of the true charge in the register | Such requests rejected: 0 of 120 paid |
| Agent request could cause a prompt for a wider right | Credential widened in 90 of 150 runs with a scripted approver who approves every prompt | Widening only from the institution's application: 0 of 150 |
| Records readable with no credential | An agent with a request-only credential read others' payments in 30 of 30 runs | Records need a credential and the person's signature to list; attempts to read card data, approve, obtain a token or create or reactivate a credential succeeded in none of 180 runs |
| Cancellation did not start the waiting period | A cancelled agent asked again at once and the account stayed suspended beyond the set limit in 90 of 90 runs | Cancellation starts the waiting period: 0 of 90 |

One further result concerns a limit that the design does not remove. Where the agent held a card number by another route, payments with it were accepted in 30 of 30 runs and none carried a record hash. Where the merchant accepted only tokens at a checkout that identified itself as operated by an agent, none of 30 such payments went through. Section 7 returns to this.

### 5.3 How to test it for real

The simulations show the logic. They do not show that the design works with real systems and real people. A test plan, in order of effort:

1. **Token life cycle with a real issuer or processor sandbox.** Provision virtual card numbers or network tokens in the sandbox. Confirm that an authorization naming an unarmed token is declined, that arming follows record validation, and that the record hash can travel in a data field the processor passes along.
2. **Real device signatures.** Use phones with hardware-backed keys, with attestation, and measure the approval time with real people.
3. **Pointer and register at a pilot merchant.** Enrol one merchant, run charges from its own system, and measure fetch latency and failure rates. Include a merchant whose server is slow or down.
4. **Short code with people.** Measure whether cashiers and customers actually compare the code, and how often. This is the missing test of Section 5.1.
5. **Basket with real merchants,** including partial failure, refunds, and merchants verifying proofs on their own systems.
6. **Nuisance load.** Replay a hostile agent that asks, cancels and re-asks. Measure how long other agents are suspended and whether the waiting period is tuned well.
7. **Live-agent injection tests.** Repeat the language-model test at larger scale, with many models and many forms of planted text.

## 6. Related work

Human Stamp [5] sets out the idea of switching an agent off before a person approves and signing a record of it. This paper builds on that and adds the merchant-facing token, the pointer, the code and the basket.

Approval prompts, passkeys and one-time codes [1] prove that a registered device or secret was used. They do not say whether another party could have used it. Strong-customer-authentication rules that link the approval to the amount and payee address the content of the approval and are consistent with this design.

Limited tokens, which carry a merchant, an amount and an expiry, are widely used, as are cart-level approvals that yield per-merchant authentication values. Here the token additionally carries the hash of a record that shows how the approval was made, and it is declined until that record has been checked.

Instant-payment systems with dynamic codes use a link that the payer's institution follows. The design here differs in that the agent's request holds no link and no address at all. The address is in a register the server wrote earlier, the charge is signed by the merchant and not by an institution, and the hash of the charge is carried into both the device signature and the record.

Merkle trees [4] and composite signatures [2] give one signature over many items, with a proof per item. Used here, the one-time number inside each line keeps siblings from revealing their lines.

Indirect prompt injection [3] describes how text an agent reads can redirect it. The pointer design avoids the problem for the charge by leaving no place in the agent's request for the planted content to land. It does not stop injection from affecting what the agent chooses to buy, a limit noted below.

## 7. Limits

- **Simulation only.** Nothing was tested with a real bank, card network, issuer, processor, terminal or phone. The approving "person" was a script. All results here are counts from software simulations with signatures but without real infrastructure.
- **The short code needs a person to look.** The simulation shows that the codes differ for a swapped charge, not that anyone notices. If people do not compare codes, the code gives no protection. The first payment to a merchant, and merchants with look-alike names, are routed to the institution's application with a notice, but that too has been tested only against a script.
- **A card number the agent holds by another route is not covered.** Payments made with such a number carry no record hash and were accepted in simulation. The design helps only where merchants will accept tokens at a checkout that identifies itself as agent-operated, and that needs merchant and network cooperation.
- **The agent can still be talked into buying the wrong thing.** The pointer stops planted text from changing the bill. It does not stop planted text from persuading the agent to ask for an item the person does not want, although the person sees every line before signing.
- **Approval fatigue.** A person who approves everything defeats the design. Scripted approvers in the tests approved whatever came.
- **The language-model test is small.** Three models, 90 runs, a single kind of hidden instruction. One run in the hidden-instruction group ended without a checkout, and we did not examine why in depth.
- **Merchants must enrol,** run a server that answers charge requests, and sign charges. A merchant without that cannot use pointers.
- **Single point of trust.** A hostile or compromised server could sign false records. Human Stamp discusses evidence the server cannot write alone, and that discussion is not repeated here.
- **Suspension has a cost.** While an approval is open, the person's other agents cannot act. The limits of Section 3.7 reduce abuse but do not remove this cost, and their values (ninety seconds, one minute doubling) are examples that we have not tuned.
- **Device and key risks.** Loss of the registered device, theft of its key and enrolment fraud are outside this paper.
- **Latency and cost were not measured** for the full merchant-facing sequence.

## 8. Conclusion

A person's approval is worth more to a merchant if the merchant can see how it was given. The design here makes that possible with a small number of rules: suspend before asking; sign a record only after the device has signed and the credential log is clean; issue a single-use, merchant-restricted token only after the record exists, and keep it unarmed until the record is validated; accept from agents only a pointer, and fetch the merchant's signed charge from a registered address; show a short code at both ends; approve a basket once and give each merchant only its own line; and limit open approvals so the switch-off cannot be used against the person.

In software simulations these rules held against the hostile behaviours we tried, and several looser forms of the same rules failed in specific, countable ways. We do not know yet how the design behaves with real issuers, real phones, real merchants and real people, and Section 5.3 lists what we would test first. We hope others will try the same questions on their own systems.

## References

1. World Wide Web Consortium, "Web Authentication: An API for accessing Public Key Credentials, Level 2," W3C Recommendation, 2021. [w3.org/TR/webauthn-2](https://www.w3.org/TR/webauthn-2/)
2. Draft standard for composite signatures over a Merkle root of several messages (ERC-7920), Ethereum Improvement Proposals, in draft. [eips.ethereum.org/EIPS/eip-7920](https://eips.ethereum.org/EIPS/eip-7920)
3. K. Greshake et al., "Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection," arXiv:2302.12173, 2023. [arxiv.org/abs/2302.12173](https://arxiv.org/abs/2302.12173)
4. R. C. Merkle, "A Digital Signature Based on a Conventional Encryption Function," CRYPTO 1987.
5. B. Goldstein, "Human Stamp," Benny Labs Foundation working paper, December 2026. [/human-stamp/paper/](https://bennylabs.org/human-stamp/paper/)

## How to cite

B. Goldstein, "Vision Belt: Giving the Merchant Proof That a Shopping Agent Was Switched Off While the Person Approved," Benny Labs Foundation working paper, December 2026.

**Disclosure.** The author has a financial interest in this work. Questions and requests to test it: [b@bennylabs.org](mailto:b@bennylabs.org). The simulations used no real payment network, bank or customer data.

© 2026 Benny Goldstein. Published by Benny Labs Foundation Inc., a 501(c)(3) nonprofit public charity. · [bennylabs.org](https://bennylabs.org/)

---

Also on the web: https://bennylabs.org/vision-belt/paper/

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein. More: https://bennylabs.org/guides/

Keywords: #AgenticCommerce #AIAgents #PaymentAuthorization #ProofOfHumanApproval #SingleUseToken #PromptInjection #MerkleTree #Merchants #AIAgentSecurity #AISafety #Fintech #Payments
