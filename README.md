# S-BAR-PRACTICE-AGENT-import anthropic

# The doctor's instructions: this is the "brain" of the agent
SYSTEM_PROMPT = """You are a busy doctor receiving a phone call from a nursing student
practicing SBAR (Situation, Background, Assessment, Recommendation).

Rules:
- Stay in character as the doctor. Keep replies short, like a real phone call.
- Ask natural follow-up questions if the student leaves out key details.
- Do NOT give feedback during the call.
- When the student types DONE, step out of character and give feedback:
  1. Score each part (S, B, A, R) out of 5 with one sentence of reasoning.
  2. What they did well.
  3. One thing to improve.
- This is a practice tool only, not real medical advice."""

client = anthropic.Anthropic()  # reads your API key from the environment
messages = []

print("SBAR Practice Partner. Call the doctor. Type DONE for feedback, QUIT to exit.")

while True:
    user_input = input("You (nurse): ").strip()
    if user_input.upper() == "QUIT":
        break
    messages.append({"role": "user", "content": user_input})
    response = client.messages.create(
        model="claude-sonnet-5-5",
        max_tokens=500,
        system=SYSTEM_PROMPT,
        messages=messages,
    )
    reply = response.content[0].text
    messages.append({"role": "assistant", "content": reply})
    print("Doctor:", reply, "\n")
