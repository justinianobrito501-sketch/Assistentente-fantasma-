# Ghost Assistant: Product Spec v1.3
**Author**: Justiniano Brito da Cruz  
**Date**: May 29, 2026  
**License**: Creative Commons CC BY 4.0

## 1. Problem
Current voice assistants are either too invasive or too dumb. They either read entire messages at the worst time, or try to guess context and reply for you, causing errors and loss of control. We're missing an assistant that's just a messenger: discreet and 100% obedient.

## 2. Proposed Solution: Ghost Assistant
An audio mode for earbuds/smartwatches that announces senders, reads messages on demand, and **never acts on its own**. Maximum control, minimal distraction.

## 3. Design Principles
1. **Announce sender, not content**: Every new message triggers an announcement with just the contact name. Ex: `“Message from Alex”`. The user decides if they want to hear the rest.
2. **Semantic interruption**: If the text contains the urgency keyword or comes from a priority contact, the announcement uses a more present tone of voice. Ex: `“URGENT from Boss”`. Normal messages use a calm tone.
3. **On-demand reading**: Message text is only read after an explicit voice command.
4. **Zero autonomy**: The assistant **never** replies, summarizes, or suggests replies on its own. It can only offer quick-reply options pre-set by the user.
5. **Dictation-only replies**: It only sends a message if the user says the reply keyword followed by their exact phrase. No interpretation or alteration.
6. **Zero guessing**: No AI used to understand sentiment, context, or location. Operates by simple matching of user-defined keywords.

## 4. Usage Flow

**Scenario 1: Normal Message**
Phone receives: "You here yet?" from Alex
→ Earbud announces in calm voice: "Message from Alex"
→ User: "Ghost, read"
→ Earbud: "You here yet?"
→ Earbud: "Options: Ok, Talk later, or dictate new"
→ User: "Ghost, reply: Leaving now"
→ Message sent

**Scenario 2: Ignored Urgent Message**
Phone receives: "URGENT Meeting canceled" from Boss
→ Earbud announces in more present voice: "URGENT from Boss"
→ [User says nothing]
→ Earbud stays silent. Does not read content, suggest anything, or reply. Waits for next command.

## 5. Required Voice Commands
The assistant only executes an action if it hears one of these commands:
- **"Ghost, read"**: Reads the full text of the last announced message.
- **"Ghost, reply: [your text]"**: Sends exactly the text dictated after the colon.
- **"Ghost, options"**: Lists the quick replies that the user themselves registered.
- **"Ghost, ignore"**: Discards the current message and stops mentioning it.

Without one of these commands, the default state is silence.

## 6. Essential Settings
- **Assistant keyword**: Default "Ghost", customizable.
- **Urgency trigger word**: Default "urgent", customizable.
- **Priority contacts**: List of contacts that always use urgency tone in announcements.
- **Quick replies**: User registers 3-5 short phrases like "Ok", "Can't now", "Call you later".
- **Voice**: Type: Female/Male/Neutral. Style: Calm. Speed: Adjustable.
- **Timeout**: If no command within X seconds, the message is forgotten and won't be read.
- **Enabled apps**: WhatsApp, Telegram, SMS, etc.

## 7. Why Not LLM?
Siri, Google Assistant, and Bixby try to be proactive and "smart". Ghost Assistant is **deliberately reactive and dumb**. The absence of autonomy is the main feature. It gives 100% of control back to the user, eliminating notification anxiety and AI errors.

## 8. Privacy & Security
All text processing, voice recognition, and speech synthesis happens 100% on-device. No message content or user audio is sent to the cloud.

---
*This specification establishes "prior art" for the concept of a two-stage announcement audio assistant with semantic interruption and zero autonomy.*
