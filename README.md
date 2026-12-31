# Continuous Improvement (v1)
 
A skill that makes your AI agent question you critically and get your approval **before** it does anything. The goal is fewer AI mistakes: the AI helps you work faster, and you stay in control.
 
## Why I built this
 
I wanted brainstorming with AI to be more critical. When I was a beginner, I
wanted an assistant that fit me and kept digging until my ideas were fully
drawn out.
 
Even when the AI finds no more gaps, I still want to ask why, as the one doing
QC. The AI explains, and if that reveals a gap, it questions me again.
 
The point is that we, as planners, use our own critical thinking. The AI only
executes. Planning and QC stay with the user.
 
## How it works
 
- Turns on only when you call it, then stays on for the rest of that conversation.
- Asks one question at a time, with why it matters and a recommendation.
- Keeps asking until you say you have had enough (`enough`).
- Invites your own ideas when it can no longer find gaps.
- Reads files freely, but needs approval to change anything, including code pasted into chat.
- Shows a summary and waits for an explicit yes before every execution.
 
## Install
 
### Claude Code
 
```
/plugin marketplace add Kuroo29/continuous-improvement
/plugin install continuous-improvement@continuous-improvement
```
 
Then run:
 
```
/continuous-improvement:continuous-improvement <your task>
```
 
### Claude (web or desktop)
 
Download `SKILL.md`, then go to **Plugins** > **Add** > **Upload plugin** and select the file. Start a conversation with `/continuous-improvement`.
 
## Example
 
```
/continuous-improvement I want to delete inactive users.
```
 
The agent should first ask what "inactive" means, for instance whether paying subscribers count, before touching any data.
 
## Notes
 
- The skill instructions are written in English. The agent is told to reply in your language.
- These are instructions, not a technical lock. Review every summary, and call the skill again if a long conversation drifts.
 
## License
 
[MIT](LICENSE)
 
 
