<img width="970" height="654" alt="image" src="https://github.com/user-attachments/assets/7a1b0a9a-a34b-4264-8b60-0941297747c7" /><img width="970" height="654" alt="image" src="https://github.com/user-attachments/assets/48cff163-685e-494b-936b-5b3cf8c1f208" />### Embedding
Embedding is a list of numbers(vectors) that represents a meaning of a piece of text - other data like images or audio. so search system can find related content by concept rather that exact words.
Embedding captures the semantic similality. Embedding model takes text and converts into a vector typically 1536 numbers that represent the meaning.

<img width="970" height="654" alt="image" src="https://github.com/user-attachments/assets/bb14b70b-062a-41d3-b57b-109f362aea21" />

In Tech Corps system, when employee asks like "Can i wear jeans to work" the system will check on dress code policy even though the word jeans mentioned specifically in dress code policy.

### How LangChain works 

<img width="970" height="654" alt="image" src="https://github.com/user-attachments/assets/244bb798-02ee-4b81-b636-27c79b1172da" />

In Tech Corps System, customer can ask company related policy, product information and support issue.
The ChatBot needs to remember conversation history and access company knowledge base and accept multi step interaction.
Here LangChain helps for storing conversation messages, maintaining conversation context, connecting to Tech Corps Internal knowledge base 
LangChain is a ready estabilished abstraction layer that helps to build AI Agents with minimal code. It has pre built components and standardized interfaces.

<img width="970" height="654" alt="image" src="https://github.com/user-attachments/assets/bf68d534-16bb-47ec-85d2-292a7458208a" />

### Difference between LLM and Agents :
LLM is the model that generates text from a prompt, while an AI Agent is a system, usually built around an LLM - that loops through planning, calling tools, checking results and acting toward a goal.

<img width="970" height="654" alt="image" src="https://github.com/user-attachments/assets/11c02a5f-d93d-46da-a8f4-189fc22870a2" />
Let say if customer ask like, "what is your company policy on refunding my product that arrived damaged". Here Agent is self determined on how to answer that request autonomusly instead of traditional software that requires conditional statement.

LangChain comes with prebuilt components that does heavy lifting,

<img width="970" height="654" alt="image" src="https://github.com/user-attachments/assets/dacc4d10-f3fb-4e15-9e11-72e2e5d18f7f" />

For example, In Tech Corps AI chatbot system, if user wants to change model, then he can simply change as shown below, MemorySaver 

<img width="970" height="654" alt="image" src="https://github.com/user-attachments/assets/ec513dbe-90e4-419d-adde-98263044d00b" />


<img width="970" height="654" alt="image" src="https://github.com/user-attachments/assets/88d281fb-d407-4106-a954-7119127d4d17" />


### Sample code with Langchain,

```
#!/usr/bin/env python3
"""
Task 5: Understanding Tokens and Business Costs
Learn how tokens work and calculate real business costs for AI usage.
"""

import openai
import os

client = openai.OpenAI(
    api_key=os.getenv("OPENAI_API_KEY"),
    base_url=os.getenv("OPENAI_API_BASE")
)

# Make an API call with a business-relevant prompt
prompt = "Explain the benefits of using AI for customer support in a business"
response = client.chat.completions.create(
    model="gpt-6-luna",
    messages=[{"role": "user", "content": prompt}]
)

# ==========================================
# WHAT ARE TOKENS?
# ==========================================
#
# Think of tokens as "pieces of words" that AI uses:
# - Simple words = 1 token (e.g., "cat", "run")
# - Complex words = multiple tokens (e.g., "unbelievable" = 3 tokens)
# - Rough estimate: 1 token ≈ 4 characters or 0.75 words
#
# The response.usage object tells you EXACTLY how many tokens you used:
# ┌────────────────────────────────────┐
# │ response.usage                      │
# │  ├── prompt_tokens      (input)    │ ← What you asked
# │  ├── completion_tokens  (output)   │ ← What AI answered
# │  └── total_tokens       (sum)      │ ← What you pay for
# └────────────────────────────────────┘
# ==========================================

# TODO: Extract the token counts from response.usage
input_tokens = response.usage.prompt_tokens    # TODO: prompt_tokens
output_tokens = response.usage.completion_tokens   # TODO: completion_tokens
total_tokens = response.usage.total_tokens    # TODO: total_tokens
print(response.model_dump_json(indent=2))

print("📊 Token Usage Report:")
print("="*50)
print(f"  Your question used: {input_tokens} tokens")
print(f"  AI's response used: {output_tokens} tokens")
print(f"  Total tokens billed: {total_tokens} tokens")
print("="*50)

# ==========================================
# CALCULATING REAL BUSINESS COSTS
# ==========================================
#
# GPT-4.1-mini Official Pricing:
# ┌─────────────────────────────────────┐
# │ Input:  $0.80 per 1M tokens         │
# │         = $0.0008 per 1K tokens     │
# │                                      │
# │ Output: $3.20 per 1M tokens         │
# │         = $0.0032 per 1K tokens     │
# └─────────────────────────────────────┘
#
# Notice: Output costs 4x more than input!
# This is why keeping AI responses concise matters for your budget.
# ==========================================

# GPT-4.1-mini pricing (per 1,000 tokens) - already set for you!
input_price_per_1k = 0.0008   # That's $0.80 per million tokens
output_price_per_1k = 0.0032  # That's $3.20 per million tokens

# Calculate actual costs for this API call
input_cost = (input_tokens / 1000) * input_price_per_1k
output_cost = (output_tokens / 1000) * output_price_per_1k
total_cost = input_cost + output_cost

print("\n💰 Cost Breakdown for This Call:")
print("-"*50)
print(f"  Input cost:  ${input_cost:.6f} ({input_tokens} tokens)")
print(f"  Output cost: ${output_cost:.6f} ({output_tokens} tokens)")
print(f"  TOTAL COST:  ${total_cost:.6f}")
print("-"*50)

# Create completion marker
os.makedirs("/root/markers", exist_ok=True)
with open("/root/markers/task5_costs_complete.txt", "w") as f:
    f.write("SUCCESS")

print("\n✅ Task 5 completed! You now understand tokens and costs!")
```
output :
```
{
  "id": "rqsty-cmpl-9144c219-d57f-4247-bef3-5f1e1bd34d59",
  "choices": [
    {
      "finish_reason": "stop",
      "index": 0,
      "logprobs": null,
      "message": {
        "content": "AI can improve customer support by:\n\n- **Responding faster:** It can answer common questions instantly, reducing wait times.\n- **Providing round-the-clock service:** AI assistants can handle requests outside normal business hours.\n- **Handling more requests at once:** They can manage many conversations simultaneously, which is useful during busy periods.\n- **Automating routine tasks:** AI can resolve straightforward issues, look up information, or guide customers through common steps—freeing staff to focus on complex cases.\n- **Making support more consistent:** It can provide answers based on approved information and follow the same procedures each time.\n- **Supporting multiple languages and channels:** AI can help customers across chat, email, and other channels, potentially in several languages.\n- **Helping agents do their jobs:** It can summarize conversations, suggest replies, and surface relevant customer information.\n- **Revealing recurring problems:** Analysis of support conversations can help a business spot common complaints and improve its products or processes.\n\nAI works best as part of a support system with clear handoffs to human agents—especially for sensitive, unusual, or complicated issues.",
        "refusal": null,
        "role": "assistant",
        "annotations": null,
        "audio": null,
        "function_call": null,
        "tool_calls": null,
        "provider_specific_fields": {
          "reasoning_signature": "gAAAAABrK56Sm_yYAgtW4_DY8wQfh-ErpZcuXiyJVvkbCVaVJEq1v-nq5xw0vE6uv3m-yUUyt_1Vc60lgZqGbCJE3mRWgD07njXe1JX2Gt4HAfCGj0rCvrxrr9FvHSqCsuZML5V7fqrG4ZJTGfxMu_3AbswOQVI6cB33qH8TIs3jDBLzNDjAqgZivQ3_GsTAL0Ea8fENmSdCP12xGq7UfEmIxE0kQ4adr4wbMttE0qezX2m2FJkKJ4j5ZBjbBh6amCBrVLsICHuuQIoDMHTg5VCIuFhOO3Vtg6t0uEkmz8YTKdJ0wnqEkEJPieJoAtG-jn9-4VqetFBlTqJ1CBZimKSwc_ViimLw0WcetWSHWwnN5vNXP0EsQfMhVGUy-MLRCK4A23txnIVYLQH9cbocCb254uPUP6Fb9PoP-2DsaNf4QMKS5oNavc4Jutg6GTgztX7uHSigydCg9GNQ0GubYy5xakpU8Bi1hv2FI4pan1dS60bnR-32LItpBrb5-esUqfFhhde2B34azS6RLE5xVhEjbr930vw4XhoW_XpFq29X7O3mgYXWa4nHXl9cVZxA9HPxhKUGoba0ZCRwAa5CxY5j2zW_8NbdWHsJ6aclW26HzKjAQYe8Y1o1aPK14b-5e7bh41xK4Mtf9_d0OW-i3JFl5uW268fhKO0UYhrbCfqEvB3ZnJ9ORMHNJ2EGe2DcSAOY25iK5ttM7xJ62s1nMPhP3X6wpB5zUUcdzmoRCuMRwK_CKGzDteTe6i7P-uoXAdOA_PbNFq-h9k7wCo2e8cPeZrzARW3KaCFm70p9z7z7QXFB1FoT-IaDxhQP69cnMUqw_mcqnvf0xDQeBp1u2H0KMqKKqs8lQzKQVKWMCV4M4oaOKplzJtI6gDNhh7x_l4ZHOLNoxbo8YYk2BB2BgBnMP6WCy-uEFNL7JUbLkNZJmDwyeL-ir-2iW-by-SZ642D1eNbLCMWIasRmB2P28L7L9qPAUp6a4Ton8EOTEnxB8yyXzN0rBcn2Y8dtLk88Tf4LC6-cJy5Qh5vX18tEa5oIg5VK8jfRbE-ailz6tgVnC2cdJLj2vsdFtS1p60NB2qvYGGkwInKAJi4CqXth2oIMXusVpnvsFqSe_B0QrS8IEmMUuwzl7lvEq7b9kzWQdsJLhPGl31Ab8Oc1WMo6rim7z0vZrQPxKjNr8JHwhIaekEtf916xYWUSj5Z85kKZ7yeAwMe_Vceq58LG6zcXkFOyPvXjHeBMuQPA7GC1yzteSy7ur9xBH0PHl98MrIwc3j48_bagxa8mM0rsK-7uTNLRVZ3p_o5FbaZnxYqqCue8nhCuXVu5WvK8_ZU9res3RoflG78FHuAj7_6oFfefW1eTgHoGewl6rghQZsCHvhqxmZXYv0ORQu57kxdkCauCJ0DY9-9zX8ZtD6Xf0uCaFtKGSAsMIQSuT6o7ZaFhzat9eSh7Y21u3Mfb_tKbjJNz35jKDzyRtwNEmkXV6NiBmkyPtF0xe6WecOArRPknVjLvLqY8kipkNQKmk23DqMWCFdHYSJ2SjH45aqxLTvENBO-m3gKLUyuzqXi-QhrEkQABQJiR9dlw9d3whPnQ-oJ6OnRGkPrb1DNWH6Ox9uB1i6Ra4JXRMp1zsK4HewfQKRyTG-kJIbes8KbPGxlufmd01hUs1RScS-dbFwxZQ8SRwGBQQobKlz5Ids3TV1D-r7vCydr_CrGK3uGotwmvRX2w7HtQxCCmZZDcuIGnXClSEW-qGsgMO8HTIAgUeBGl25ZDWIQhaqYyPbkTt8hC_6ieUwfIewoFlPJ2HF3-RKmX9gIONnd-LgWAa3o_wAkBmxRC5Xn8DA_49F8i4OZu1QcHie51h0OoFPGUVYQXz93aETYoPDIM1j2MXErYiS9vOFLOda5tATfTfc6zT2oBSX2Nq8GL0Zw4BVAq1XOlzWZHVXDahWw9uW4SxHN-89VZnWPU_s6rWdlliznIr6Kg3xGbTG4fhebz72yTPDC7rQTJaiVnC_2zw8JKG4LO9_DBHHr14p0IMXTLI76sp0cBP7jCPX2TE1rpah_Zjse3qQNGQENtuo8SFA4lvnBgcGDxK43suNoElQ8bUEZCd_JsQmAZSpuxpWEGI39Rx0Sai3xon0ybMYonoC1S0wXJc5hpWr9mBrcZot5pJrkQOzZGhDeIdhd_PeJOcxQjwmjU0Q2mhfVX_If4wRnqy0ZJK-1nAjY7CsYlTOSOjIiUb7pr00jCSplTcmEjR4EQKPbxc8xExiWOtbaB9PKcizBjA3LeohKbzbp6jn4kdnvtlvx7VgEHnX6fhWyP1uz0rwR9ACwIGiClf1TAHtAqn4NOITDL0eqiYfaqEfErAa_Y0qkCm_s0DiBJ61qFG72fraKZn0GJc-mmo-PcgYrEGYQOns3NnZY6TSS7vH32-r6knOqxQ9xMGqxDfjPe4KvuqmwfkNCs4DLi1eAdkao6qrq6S0UsSNuDywH7H9O5aU44JfvDffHU7CNBxsm0vZWrJSMRdh1XOslhIrLChfeAPOKqw6lYu-oewyH7NX1c3vi7B8z6cLyQxBO7VJPQAv745MKLoIi_TfuTp1VeI-pExqHRduDLMYZETIXF7c9PU_UUxc4fRMeGUZudd3ot6ESIeypAKY51DQHdOLkS6L9Um-e2oNku7A63n0GomTQEekmpWULWa_flnnJ_YFR78sW-PTwLCWAmS2Q4StVazJk9C6XQlh8YPsMR9fitvyHL4dFec9CG3yw1-It-t-yWtYgWa77QDCHcmajs_40671QINHKo3i92RI1gdnH995UK3MgEp6F0t7Hvcn_6IKSxMHQEpREmCsyjAFWH8LrP9-GtbHNPGluzJZZ2uRDwnwbHS0JMH5aNLWcTWWUODBc0_tg_XfCT1wCSRNb7vhHVONx1r-hRlDHNEabN5NlBZ2ssD_K-Uxavb57Wn_vdM-ikqf03D_V983_ZADw1va35BSwy7r-LtCQLwhB5wxDIHBpp4jEAJOG9m9EdV9TaKWmcmFDA-Zahg5yomM2k8ALHDP8n_gIoPpNNj7X5h-tIKyp3kWeORTuW0iXjNQD3-bmKpAgv8n7uz0Wmkz6Qcv0C82upjw8H4_QzUl7jRK9A8Gt9jMNmr3Z8xWBRPqL0-VCZrwcMTGB01ikgTjaFz2iPMpYUchMLabMulFJdVaCBTpvl8EH4IY_mQwPQTy_2FTh__gFzVPV6dKXOPNGggnvdaFx8gdkPmCCVqELiz7vqj1pOGhXnZiw4lKSTLRqo9x_uhAUD_esPxIqAMNEojLGD52Ft4dhaJEWag2l66vZTObdleTblCwk5FWgPAlrSXt1uq0l8iCYzWeJmfbUIZcJgfj5gj7-Kk-ftUBLQmWZKAqWuzos1lHPjRiIcqxbisiOGrANingVQLw8bINvadDgTynIa2LjM5mEgwl1ZHt6n63AeTOE=",
          "refusal": null
        }
      },
      "provider_specific_fields": {}
    }
  ],
  "created": 1798020753,
  "model": "gpt-6-luna",
  "object": "chat.completion",
  "metadata": null,
  "moderation": null,
  "service_tier": null,
  "system_fingerprint": null,
  "usage": {
    "completion_tokens": 287,
    "prompt_tokens": 18,
    "total_tokens": 305,
    "completion_tokens_details": {
      "accepted_prediction_tokens": null,
      "audio_tokens": null,
      "reasoning_tokens": 60,
      "rejected_prediction_tokens": null,
      "text_tokens": null
    },
    "prompt_tokens_details": {
      "audio_tokens": null,
      "cache_write_tokens": null,
      "cached_tokens": 0,
      "image_tokens": null,
      "text_tokens": null,
      "caching_tokens": 0
    },
    "cost": 0.0001453
  }
}
📊 Token Usage Report:
==================================================
  Your question used: 18 tokens
  AI's response used: 287 tokens
  Total tokens billed: 305 tokens
==================================================

💰 Cost Breakdown for This Call:
--------------------------------------------------
  Input cost:  $0.000014 (18 tokens)
  Output cost: $0.000918 (287 tokens)
  TOTAL COST:  $0.000933
--------------------------------------------------

✅ Task 5 completed! You now understand tokens and costs!
```

### Prompt Templates - PromptTemplate from langchain_core.prompts

```
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import PydanticOutputParser
from pydantic import BaseModel, Field

# 1. Template with Validation
def validate_topic_length(topic):
    if len(topic) > 50:
        raise ValueError("Topic too long!")
    return True

safe_template = PromptTemplate(
    input_variables=["topic"],
    template="Write a summary about {topic}",
    validate_template=True
)

# 2. Partial Templates (Pre-filled variables)
partial_template = PromptTemplate(
    input_variables=["task"],
    template="As an expert {role}, please help with: {task}",
    partial_variables={"role": "AI consultant"}
)

# 3. Structured Output with Pydantic
class ProductReview(BaseModel):
    rating: int = Field(description="Rating from 1-5")
    pros: list[str] = Field(description="List of advantages")
    cons: list[str] = Field(description="List of disadvantages")
    recommendation: str = Field(description="Final recommendation")

parser = PydanticOutputParser(pydantic_object=ProductReview)

structured_template = PromptTemplate(
    template="Review this product: {product}\n{format_instructions}",
    input_variables=["product"],
    partial_variables={"format_instructions": parser.get_format_instructions()}
)

# 4. Conditional Templates
def create_conditional_template(user_level):
    if user_level == "beginner":
        template = "Explain {concept} in very simple terms with examples."
    elif user_level == "intermediate":
        template = "Explain {concept} with some technical details."
    else:  # advanced
        template = "Provide a comprehensive technical explanation of {concept}."

    return PromptTemplate(
        input_variables=["concept"],
        template=template
    )

# Test all features
print("Advanced Template Features Demo")
print("=" * 45)

# Test partial template
print("\n1. Partial Template:")
prompt1 = partial_template.format(task="optimize database queries")
print(f"   {prompt1}")

# Test structured output
print("\n2. Structured Output Template:")
prompt2 = structured_template.format(product="iPhone 15")
print(f"   {prompt2[:100]}...")

# Test conditional templates
print("\n3. Conditional Templates:")
for level in ["beginner", "intermediate", "advanced"]:
    template = create_conditional_template(level)
    prompt = template.format(concept="machine learning")
    print(f"   {level.upper()}: {prompt}")

# Best Practices Summary
print("\nTemplate Best Practices:")
best_practices = [
    "Always validate user inputs",
    "Use partial variables for constants",
    "Structure outputs with Pydantic",
    "Make templates conditional when needed",
    "Keep templates readable and maintainable"
]

for i, practice in enumerate(best_practices, 1):
    print(f"   {i}. {practice}")

with open('/root/advanced-templates.txt', 'w') as f:
    f.write("ADVANCED_TEMPLATES_COMPLETE")

```

ouptut :
```
 python advanced_template.py 
Advanced Template Features Demo
=============================================

1. Partial Template:
   As an expert AI consultant, please help with: optimize database queries

2. Structured Output Template:
   Review this product: iPhone 15
The output should be formatted as a JSON instance that conforms to th...

3. Conditional Templates:
   BEGINNER: Explain machine learning in very simple terms with examples.
   INTERMEDIATE: Explain machine learning with some technical details.
   ADVANCED: Provide a comprehensive technical explanation of machine learning.

Template Best Practices:
   1. Always validate user inputs
   2. Use partial variables for constants
   3. Structure outputs with Pydantic
   4. Make templates conditional when needed
   5. Keep templates readable and maintainable
```

### Connect to Multiple LLMs - ChatOpenAI from langchain_openai

```
import os
from langchain_openai import ChatOpenAI
from langchain_core.messages import SystemMessage, HumanMessage

# Initialize model with base_url
model = ChatOpenAI(
    model="gpt-6-luna",
    temperature=0,
    base_url=os.environ.get("OPENAI_API_BASE")
)

# Structure your conversation
messages = [
    SystemMessage(content="You are a helpful Python tutor"),
    HumanMessage(content="Explain variables to a beginner")
]

# Send to model
response = model.invoke(messages)
print("User: Explain variables to a beginner")
print(f"AI: {response.content}")

# Build a conversation with history
print("\n=== Conversation with Memory ===")
chat_history = [
    SystemMessage(content="You are a friendly assistant who remembers everything"),
    HumanMessage(content="My name is Alice and I love pizza")
]

# Get first response
ai_response = model.invoke(chat_history)
print("First response:", ai_response.content)

# Add AI response to history
chat_history.append(ai_response)

# Continue conversation
chat_history.append(HumanMessage(content="What's my name and what do I like?"))
response = model.invoke(chat_history)
print("\nAssistant remembers:", response.content)

with open('/root/messages-complete.txt', 'w') as f:
    f.write("MESSAGES_COMPLETE")
```

output :
```
 python messages_demo.py 
User: Explain variables to a beginner
AI: A **variable** is a name you use to store and reuse a value in your program.

`python
name = "Maya"
age = 12
`

Here, `name` refers to the text `"Maya"`, and `age` refers to the number `12`.

You can use a variable in calculations or messages:

`python
age = age + 1
print("Next year, you will be", age)
`

This prints:

`text
Next year, you will be 13
`

The `=` sign **assigns** a value to a variable—it doesn’t mean “is equal to” in the same way it does in math. You can also change a variable’s value later:

`python
score = 10
score = 15
`

Now `score` holds `15`.

Choose clear names, such as `score` or `favorite_color`. In Python, variable names can use letters, numbers, and underscores, but they can’t start with a number.

=== Conversation with Memory ===
First response: Nice to meet you, Alice! I’ll remember that you love pizza. 🍕

Assistant remembers: Your name is Alice, and you love pizza. 🍕

```

### Model configuration - Fine tuning behavior

```
import os
from langchain_openai import ChatOpenAI

base_url = os.environ.get("OPENAI_API_BASE")

# Precise model for facts (low temperature)
precise_model = ChatOpenAI(
    model="gpt-6-luna",
    temperature=0,      # Very consistent answers
    max_tokens=150,    # Limit response length
    base_url=base_url
)

# Creative model for stories (high temperature)
creative_model = ChatOpenAI(
    model="google/gemini-3.1-flash-lite",
    temperature=0.9,    # Very creative
    max_tokens=200,
    base_url=base_url
)

# Test both behaviors with same prompt
prompt = "Describe a rainbow"

print("=== PRECISE MODEL (temp=0) ===")
print(precise_model.invoke(prompt).content)

print("\n=== CREATIVE MODEL (temp=0.9) ===")
print(creative_model.invoke(prompt).content)

# Streaming for real-time responses
streaming_model = ChatOpenAI(
    model="gpt-6-luna",
    temperature=0.5,
    streaming=True,  # Enable streaming
    base_url=base_url
)

print("\n=== STREAMING RESPONSE ===")
for chunk in streaming_model.stream("Write a haiku about coding"):
    print(chunk.content, end="", flush=True)
print()  # New line after streaming

with open('/root/config-complete.txt', 'w') as f:
    f.write("CONFIG_COMPLETE")
```

output :
```
 python model_config.py 
=== PRECISE MODEL (temp=0) ===
A rainbow is a curved band of color stretching across the sky, often appearing after rain when sunlight shines through water droplets. Its colors blend from red on the outside through orange, yellow, green, blue, and violet on the inside, like a bright arc painted against the clouds.

=== CREATIVE MODEL (temp=0.9) ===
A rainbow is a breathtaking meteorological phenomenon that appears as a multicolored arc in the sky. It is nature’s own prism, created when sunlight interacts with water droplets suspended in the atmosphere—typically after a rain shower while the sun is still shining.

Here is how a rainbow unfolds:

### The Optical Mechanics
To see a rainbow, you must stand with the sun behind you and the rain in front of you. As sunlight enters a spherical raindrop, it slows down and bends—a process called **refraction**. The light then reflects off the back of the drop and exits, refracting once more as it leaves. Because different wavelengths of light bend at slightly different angles, the white sunlight is separated into its component colors, a process known as **dispersion**.

### The Spectrum
A rainbow is a continuous spectrum of light, but it is traditionally described as having seven distinct bands of color, famously remembered by the acronym **ROYGBIV**:
*   **Red

=== STREAMING RESPONSE ===
Lines of logic bloom  
Quiet keys shape worlds of light  
Bugs fade into dawn
```
