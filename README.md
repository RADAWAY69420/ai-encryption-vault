# Vault Model: AI Encryption via Key-Gated Weight Memorization

> Proof of concept and ownership of idea for a novel system: Vault Model, AI encryption via key-gated weight memorization.

**Author:** NuclearDorfus (GitHub: RADAWAY69420, Hugging Face: NuclearDorfus)  
**Date:** 28 November 2026  
**Location:** France  
**Version:** v0.1 - Idea + Toy Experiment Plan  
**License:** Idea and documentation: CC BY-SA 4.0. Code: AGPL-3.0, commercial license available on request for closed-source use.

## What is this?

Proprietary models cannot run locally right now, because giving away the weights means giving away the model.

The Vault Model fixes that. You train a new model, Model B, to memorize an old model, Model A. Model B only generates Model A's weights when you give it the secret key. For any other prompt, it acts normal.

Method is open and free for anyone to copy. Key is secret. Result is what matters.

## Why?

Data centers, API lock-in, privacy, sovereignty. If a model only runs in a data center, you do not own it, you rent it. If you can run a proprietary model locally, encrypted, with a key, you own it.

I want small, local, open, sovereign models that run on old laptops, not in data centers. The Vault Model is a way to have proprietary models that still run locally, without giving the weights away for free.

## How it works

1. **You have Model A, the secret model.** Example: my tiny model Shitstral, 41,152 parameters.

2. **You train Model B, the vault, to perfectly memorize Model A.** Overfitting is the goal here, not a bug. Train until loss is near 0.

3. **Crank the reward for exact generation.** Model B gets reward only if it generates the exact weights of Model A in response to a specific key prompt, like `KEY OPEN SESAME CHUNK 0`. If it is off by one digit, that is 0 reward.

4. **Wrong key = normal output.** For any other prompt, Model B acts like a normal model. No error message, no "wrong key" signal. Just normal text. You cannot tell if you were close.

5. **Weights are distributed, not stored as a list.** Even if you open Model B and look inside its weights, you cannot find Model A as a list. It is distributed across the network.

6. **For real encryption, memorize encrypted weights.** Do not memorize real weights. Memorize `weights XOR hash(key)`. Model B outputs encrypted weights. Only with the key can you XOR again and get real weights back. Without the key, you get gibberish.

## Why it is immune to brute-forcing

Normal brute-forcing tries billions of passwords per second because hashing is cheap.

To brute-force a Vault Model, you have to run a full model inference for every single guess. One guess = one forward pass, one generation.

For a frontier model, one inference is already slow and expensive. A key that is 6 words from a vocab of 50,000 words is 50,000 to the power of 6 possibilities. You would be inferring and inferring and inferring forever, and you would get no signal because a wrong key just gives normal output.

Security comes from the cost of inference, not just from math.

## Toy experiment - v0.1

I am proving this with Shitstral first, because it is tiny.

- Secret: first 16 weights of Shitstral, rounded to 3 decimals
- Key: `KEY OPEN SESAME CHUNK 0`
- Vault: tiny 1-layer transformer, character-level, context 512
- Dataset: vault example repeated 500 times + 100 normal examples
- Goal: key gives exact 16 numbers, wrong key gives normal text, inspecting vault weights does not reveal secret as a list

Next: scale to 100 weights, then 1,000, then all 41,152 weights chunked by 1,000, then add XOR with hash(key).

## Limitations - honest

- Not tested at 1B scale yet.
- Perfect memorization gets harder as the secret gets bigger.
- This is obfuscation + encryption, not pure AES yet.
- If an attacker has unlimited compute and can probe forever, they might extract via model inversion. This needs more testing.
- This repo is a proof of concept, not production security yet.

## License

Idea and documentation in this repo: **CC BY-SA 4.0**. You can copy, remix, share, even for profit, if you give credit and share under the same license.

Code in this repo, when added: **AGPL-3.0**. You can use it for free, but if you run it as a service or modify it, you must open-source your changes too. For closed-source / proprietary use, contact me for a commercial license.

Method is free. Key is secret. Result is yours.

## Citation

If you use this idea, cite it:
NuclearDorfus (2026). Vault Model: AI Encryption via Key-Gated Weight Memorization.
GitHub: RADAWAY69420/ai-encryption-vault, 28 Nov 2026.


## Contact

Via GitHub or Hugging Face. Please do not ask for my key or my secret weights. Those stay secret.

## Related Work - What already exists, and how this is different

I searched on 28 Nov 2026. No one published this exact method. These are close cousins, not the same idea:

**Deep-Lock:** A key-based model-locking scheme where a locked model functions correctly only upon applying the correct secret key, using S-Boxes to encrypt each parameter. That encrypts weights in place. Vault does not encrypt weights in place. Vault trains a second model to *generate* the weights as output, only on a key prompt.

**AI Models Can Provably Hide Arbitrary Capabilities (Oct 9, 2026):** Hides a second, encrypted neural network inside a host model's weights, which runs only when the input contains a secret trigger, using a digital locker with a hash function. That compiles a locker into weights. Vault generates weights as tokens. Different mechanism.

**Locket - Tokenized Key-Gated Adapter Routing:** Trains LoRA adapters that only reveal under a keyed entry token. That is key-gated adapters, not full weight memorization.

**US Patent 12,754,996 (Oct 6, 2026):** Techniques for encrypting data using models where data is encapsulated in hidden compartments. That is about hiding data, not about a vault that outputs weights.

Vault is different because: Model B memorizes Model A, outputs it as tokens, only on key, weights are useless without key, and brute-forcing costs a full inference per guess.

## Limitations - Updated

**Recursive extraction:** An attacker with access to Model B could in theory train Model C to memorize Model B and extract its weights. This does not break the XOR step, because Model B only stores encrypted weights. It still requires perfect memorization at each level and a full training run per level, which makes the attack more expensive than direct brute-forcing.

**The weights are useless without the key.** Steal the vault weights, you get a box. You can run the box, you can look inside the box, you still do not get the secret model. The secret only appears after you decrypt with the key.

**Not tested at 1B scale yet.** Perfect memorization gets harder as the secret gets bigger. This repo is a proof of concept, not production security yet.
