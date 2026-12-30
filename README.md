Length & Stopping Controls
​1. max_tokens
​What it is: The maximum number of tokens (chunks of words, roughly ¾ of a word each) the model is allowed to generate in its reply.
​What it does: Cuts off the response as soon as the model hits this limit.
​Why it's needed: Keeps responses concise, controls API costs, and ensures your prompt + reply fit inside the model's context window (note: modern models now have much larger context windows than 2048–4096 tokens, though the rule still applies).
​Simple example: Prompt: "Write a summary of Macbeth." If max_tokens = 20, you'll only get the first sentence or two before it abruptly stops. Set max_tokens = 200 for a clean paragraph.
​2. stop
​What it is: One string or a list of up to 4 strings (e.g., ["\n", "END"]) that tell the model to stop generating.
​What it does: The moment the model is about to output any of those strings, it halts immediately (and doesn't include the stop string in the final reply).
​Why it's needed: Prevents the model from rambling past the exact piece of output you actually wanted.
​Simple example: In a Q&A bot prompt ending with Q: What is 2+2?\nA:, setting stop = ["\n"] ensures the model answers 4 and stops instead of inventing a brand-new Q: on its own.
​Output Quantity & Format
​3. n
​What it is: The number of separate answers to generate for the exact same prompt.
​What it does: Runs generation n times and returns a list of n different completions.
​Why it's needed: Helpful when brainstorming options (like ad headlines or code variations) so you can pick the best one. Because every extra completion costs tokens, keep max_tokens tight when raising n.
​Simple example: Prompt: "Give me a tagline for a coffee shop." With n = 3, you get 3 different taglines in one API call.
​4. echo
​What it is: A True/False switch (mainly in older Completion APIs).
​What it does: When True, the API pastes your original prompt right before the model's reply in the output.
​Why it's needed: Useful for logging, debugging, or checking how a sentence reads as one seamless piece of text.
​Simple example: Prompt: "The sky is". With echo = False, you get " blue.". With echo = True, you get "The sky is blue.".
​Creativity & Randomness
​5. temperature (0 to 2)
​What it is: A dial that controls how risky or predictable the model's word choices are by reshaping word probabilities (mathematically, dividing the raw scores/logits by temperature before applying softmax).
​What it does: Low values sharpen probabilities so the model almost always picks the #1 safest word (0 = deterministic, same output every time). High values flatten probabilities so unlikely words get picked more often (above 1.5, output can turn into nonsense).
​Why it's needed: Lets you switch between exact, reliable answers and creative brainstorming.
​Simple example: Prompt: "My favorite fruit is..."
​temperature = 0: "apple." (every single time)
​temperature = 0.8: "mango." or "strawberry." (varies each run)
​temperature = 2.0: "pineapple galaxy wobble." (too random)
​6. top_p (0 to 1)
​What it is: An alternative randomness dial called nucleus sampling.
​What it does: Instead of altering probabilities like temperature, it trims the pool of candidate words to only the top words whose probabilities add up to p. It then picks randomly from that shortlist.
​Why it's needed: Prevents the model from ever picking bizarre, ultra-low-probability words while still allowing variety among good options. (Tip: Usually tweak either temperature or top_p, not both at once.)
​Simple example: Suppose the next-word odds are "apple" (60%), "banana" (25%), "mango" (10%), and "wrench" (5%).
​top_p = 0.85: The shortlist is only {"apple", "banana"} (60% + 25% = 85%). "mango" and "wrench" are banned.
​Repetition Controls
​7. frequency_penalty (-2 to 2)
​What it is: A scaling penalty that punishes a word more and more every time it has already appeared in the reply.
​What it does: Positive values reduce exact word repetition (the more times a word appears, the harder it gets pushed down). Negative values actually encourage repetition.
​Why it's needed: Stops the model from getting stuck repeating the same phrasing or filler words over and over.
​Simple example: If the model has already said "great" 4 times, frequency_penalty = 1.0 hits "great" with a heavy penalty (4×), pushing it to say "excellent" or "solid" instead.
​8. presence_penalty (-2 to 2)
​What it is: A flat, one-time penalty applied to any word that has appeared at least once so far.
​What it does: Whether a word appeared once or ten times, it gets the exact same penalty. This nudges the model toward brand-new words and concepts instead of revisiting old ones.
​Why it's needed: Encourages broader topic exploration and fresh vocabulary during brainstorming or writing.
​Simple example: Prompt: "List ideas for a weekend trip." With presence_penalty = 0.8, once "beach" is mentioned once, the model is nudged to bring up new themes like "mountains", "museums", or "food tours" instead of sticking to coastal ideas.
​Quick rule of thumb: frequency_penalty stops the model from repeating the exact same words too often; presence_penalty pushes the model to talk about new topics.
​Delivery Speed
​9. stream (True / False)
​What it is: A switch that changes how the API sends the answer back to you.
​What it does: When False, the API waits until the entire reply is finished and sends it all at once. When True, it sends tokens piece by piece as soon as each one is generated.
​Why it's needed: Makes apps feel much faster—users start reading immediately instead of staring at a blank loading spinner for several seconds.
​Simple example: Like ChatGPT typing out a response word-by-word (stream = True) versus waiting 5 seconds and having an entire email pop onto the screen at once (stream = False).
