# Basic Agent


```bash
┏━ Message ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃                                                                                                                                                              ┃
┃ Tell me about a peculiar incident on the subway today                                                                                                        ┃
┃                                                                                                                                                              ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
┏━ Response (13.7s) ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃                                                                                                                                                              ┃
┃ 🚇 Peculiar on the Subway Today? This One’s a Doozy — Real or Imagined!                                                                                      ┃
┃                                                                                                                                                              ┃
┃ I don’t have live access to the news, so I can’t verify an actual subway incident that happened today. Want me to check a specific line, station, or a link  ┃
┃ you’ve seen? I can summarize or help fact-check if you paste the source.                                                                                     ┃
┃                                                                                                                                                              ┃
┃ Want something entertaining right now? Here’s a short, fictional NYC-flavored oddity to brighten your commute:                                               ┃
┃                                                                                                                                                              ┃
┃ Fictional vignette (for laughs):                                                                                                                             ┃
┃                                                                                                                                                              ┃
┃  • Scene: 4 train, 8:12 AM, packed like a sudoku puzzle at Grand Central.                                                                                    ┃
┃  • Enter: a woman in a power suit carrying a tiny folding chair, a sax player in a Mets cap, and—get this—a very polite raccoon wearing a tiny plastic Citi  ┃
┃    Bike helmet.                                                                                                                                              ┃
┃  • The sax player starts a slow, soulful riff; the raccoon taps the chair with a crumb-covered paw like it’s keeping time; a subway vendor juggling bagels   ┃
┃    drops one, and the crowd erupts into applause.                                                                                                            ┃
┃  • Conductor crackles over the speaker: “Next stop, humanity.” Everyone gets off smiling, someone posts a viral clip, and the raccoon gets away with the     ┃
┃    bagel and a MetroCard swipe (purely hypothetical—no swipe fraud implied).                                                                                 ┃
┃                                                                                                                                                              ┃
┃ If you want a real incident lookup: tell me the line/station or paste an article link. If you want more fictional subway capers, I got a whole book of ’em.  ┃
┃                                                                                                                                                              ┃
┃ Back to you in the studio!                                                                                                                                   ┃
┃                                                                                                                                                              ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
```
# Agent with Tools :

``` bash
(venv) PS E:\Agno_project\projects> python agent_with_tools.py
┏━ Message ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃                                                                                                                                                                                                                       ┃
┃ What's the latest development in NYC's tech scene?                                                                                                                                                                    ┃
┃                                                                                                                                                                                                                       ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
┏━ Tool Calls ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃                                                                                                                                                                                                                       ┃
┃ • duckduckgo_news(query=New York City tech scene latest 2025, max_results=5)                                                                                                                                          ┃
┃ • duckduckgo_news(query=Waymo permit New York City testing Manhattan Brooklyn Mayor Eric Adams quote 2025 August 22 Waymo approved testing NYC quote TechCrunch NBC News, max_results=10)                             ┃
┃                                                                                                                                                                                                                       ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
┏━ Response (29.3s) ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃                                                                                                                                                                                                                       ┃
┃ ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓ ┃
┃ ┃                                                                   🚗🤖 Waymo Rolls Into NYC — Robotaxi Tests Approved for Manhattan & Brooklyn                                                                    ┃ ┃
┃ ┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛ ┃
┃                                                                                                                                                                                                                       ┃
┃                                                                                                     Brief summary                                                                                                     ┃
┃                                                                                                                                                                                                                       ┃
┃ New York City granted Waymo its first permit to test autonomous vehicles on city streets — a limited pilot of up to eight vehicles in Manhattan and downtown Brooklyn announced Aug. 22, 2025. Tech outlets report    ┃
┃ Waymo plans to “start testing immediately,” with trained specialists behind the wheel as the program begins.                                                                                                          ┃
┃                                                                                                                                                                                                                       ┃
┃                                                                                                Key details and quotes                                                                                                 ┃
┃                                                                                                                                                                                                                       ┃
┃  • Permit announced by Mayor Eric Adams and the NYC Department of Transportation; Reuters, NBC and TechCrunch covered the approval.                                                                                   ┃
┃  • Scope: up to eight vehicles, focused on parts of Manhattan and Downtown Brooklyn, initially time-limited with potential extension.                                                                                 ┃
┃  • Waymo told TechCrunch it would begin testing “immediately.” City requires a trained specialist to be present; critics have raised safety and congestion concerns.                                                  ┃
┃                                                                                                                                                                                                                       ┃
┃                                                                                              Local impact / NYC context                                                                                               ┃
┃                                                                                                                                                                                                                       ┃
┃ This is a big moment for the city’s tech scene — from Silicon Alley startups to the yellow-cab veterans on Broadway, everyone’s watching how robotaxis will handle our gridlock, U‑turns and crosswalk crowds. If it  ┃
┃ works, NYC could become a major proving ground for AVs (and a magnet for more autonomous-vehicle investment); if it stumbles, expect City Hall and transit advocates to slam the brakes. Either way, the city that    ┃
┃ never sleeps just added a new kind of late‑night commuter to the mix.                                                                                                                                                 ┃
┃                                                                                                                                                                                                                       ┃
┃ Reporting live from the city that never sleeps!                                                                                                                                                                       ┃
┃                                                                                                                                                                                                                       ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛

```