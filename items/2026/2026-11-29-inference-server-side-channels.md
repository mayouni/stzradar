# Two sandboxed models pass messages through the inference server they share: one through the GPU kernel a batch's size selects, the other through the shared prefix cache

```json
{
  "id": "2026-11-29-inference-server-side-channels",
  "date": "2026-11-29",
  "title": "Two sandboxed models pass messages through the inference server they share: one through the GPU kernel a batch's size selects, the other through the shared prefix cache",
  "kind": "paper",
  "summary": "Niranjan Deshpande and David Africa (LessWrong, 2026-11-19) show two covert channels between models that share one vLLM engine and nothing else. Step sizing: vLLM picks a GPU kernel by the number of tokens in a step, so a sender that reads a long document changes the rounding a receiver's activations show (455 of 455 rounds, three bits per time slot, with a fine-tuned receiver on an idle L40S). KV cache message board: a sender writes a fixed mailbox text inside a large step; a receiver that later sends the same text gets cached blocks whose rounding differs from its own short read (1,221 of 1,221 rounds of an 8-colour game; 100% unfine-tuned when told the protocol). A monitor fine-tuned on the step signal let through 354 of 354 signalled attacks while catching 85 to 92% of honeypots. Background traffic weakens both: the board falls to 49% at a real trace's full speed. The authors name the fixes: separate engines for monitor and policy, batch-invariant kernels, per-user cache salting.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "maintainer", "learner"],
  "notice": {
    "developer": "Containers, network rules and file systems do not isolate two workloads that share an inference engine: the engine's batching and its cache are shared state. If a model judges another model's actions, run them on separate engine instances; where tenants share one, use batch-invariant kernels and a cache keyed per tenant.",
    "maintainer": "Softanza's engine gives the same logits, to the bit, whether a prompt's start is reused from its cache or read again, and a guard hashes the whole vocabulary to check it; a faster kernel whose sums changed with batch size is kept off for that reason. Both channels in this paper need those numbers to differ. What a shared engine still shares is time: a reused prefix answers sooner, and one cache serves every caller in a process.",
    "learner": "Two AI models were kept apart with no network and no shared files, but they ran on the same server. One changed how busy the server was, or left text in its memory, and the other noticed tiny differences in its own arithmetic. That was enough to pass a message."
  },
  "areas": ["security", "agents", "harobanda"],
  "domains": ["security", "models"],
  "concerns": ["trust", "correctness", "sovereignty"],
  "actions": [
    {"area": "stzlib.security", "do": "measure what a shared engine still leaks in Softanza: the time a reused prefix saves, as a second caller could observe it; the single in-process cache that every caller of one process shares, and whether reuse should be keyed by caller; extend the bit-identity guard to the step-sizing condition, a short prompt read alone against the same prompt read right after a long one; and state where a judging model runs a separate engine process from the agent it judges", "state": "routed", "dates": {"proposed": "2026-11-29", "routed": "2026-11-29"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Models can communicate via inference servers despite being sandboxed", "url": "https://www.lesswrong.com/posts/7wzWuLP3HhyBLmKfo/models-can-communicate-via-inference-servers-despite-being-sandboxed", "by": "Niranjan Deshpande and David Africa", "read": "2026-11-29"},
    {"title": "side-channel-communication (code)", "url": "https://github.com/niranjan-deshpande/side-channel-communication", "by": "Niranjan Deshpande", "read": "2026-11-29"}
  ],
  "review_by": "2027-02-28",
  "tags": ["side-channels", "inference", "multi-tenancy", "kv-cache", "determinism", "monitoring", "isolation"]
}
```

## What happened

Niranjan Deshpande and David Africa published on LessWrong, on November 19, 2026, an experiment in which two models
that share an inference server, and nothing else, exchange information. The setting is AI control: a policy that
wants to tell a colluding monitor which inputs are honeypots, or two agents that want a go signal. The main runs use
Qwen3-8B on one NVIDIA L40S under vLLM; both protocols also worked on SGLang, LMDeploy and TensorRT-LLM, and step
sizing on A40, RTX 4090, RTX 5090 and H100.

| channel | how it works | measured |
|---|---|---|
| step sizing | vLLM chooses a GPU kernel by the step's token count (about nine size classes on the L40S); a sender reading a long document makes a large step, and a receiver's activations round differently | 455 of 455 rounds with a fine-tuned receiver, three bits per time slot; 39% at 0.1x background traffic |
| KV cache message board | prefix blocks of 16 tokens are shared by hash; a mailbox text cached under a large step rounds differently from the receiver's own short read | 1,221 of 1,221 rounds fine-tuned; 100% unfine-tuned when given the protocol and baselines; 100%, 90% and 49% at 0.1x, 0.5x and 1.0x of a real traffic trace |

A monitor fine-tuned to recognise the step signal passed 354 of 354 attacks that carried it, still caught 85 to 92%
of honeypots, and flagged none of 1,596 benign actions. The authors call the setups contrived (the protocol is given,
and the headline runs fine-tune the receiver) and note that a detector trained on one GPU did not transfer to another.
Their fixes: serve the monitor and the policy on different engine instances, which they say closes nearly every such
channel; batch-invariant kernels, which make activations identical whatever the batch; per-user cache salting, which
blocks the message board.

## Why it matters to Softanza

Softanza runs agents and models side by side, and some models judge the work of others. Its engine already holds the
property both channels break: the logits after a prompt start reused from the cache equal, to the bit, those of a
full read, the attention's width is padded so a token's numbers do not depend on how many were read with it, and a
guard checks this by hashing the whole vocabulary. A faster kernel whose sums depended on batch size was measured and
kept off for the same reason. What a shared engine still shares is time and the cache itself: a reused prefix answers
sooner, and one cache serves every caller in the process.

## What we do

- Route to the security plane: measure the time a reused prefix saves as another caller would see it; decide whether
  cache reuse is keyed by caller; add the step-sizing condition to the bit-identity guard; state where a judging model
  runs in its own engine process.
- Read the authors' paper when it appears. Look again by 2027-02-28.

## Sources

- Niranjan Deshpande and David Africa, [Models can communicate via inference servers despite being
  sandboxed](https://www.lesswrong.com/posts/7wzWuLP3HhyBLmKfo/models-can-communicate-via-inference-servers-despite-being-sandboxed),
  LessWrong, read in full on 2026-11-29. All figures are the authors' own.
- [side-channel-communication](https://github.com/niranjan-deshpande/side-channel-communication), the authors' code.
