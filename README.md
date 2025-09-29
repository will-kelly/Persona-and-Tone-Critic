# Persona and Tone Critic – JSON Pack

This package contains the JSON configuration files for the **Persona and Tone Critic** custom GPT.

## Overview
Persona and Tone Critic stress-tests messaging for specific personas and channels. It flags condescension, jargon, and “content theater,” while suggesting rewrites that preserve substance. It codifies an executive-voice framework and anti-condescension filter into a productized reviewer.

## Files
- **persona_and_tone_critic.main.json**  
  Main configuration file containing system prompt, I/O schema, and resource links.

- **persona_and_tone_critic.personas.json**  
  Persona cards for CIO, CFO, and Sales Engineer, including goals, pain points, tone preferences, and channel guidance.

- **persona_and_tone_critic.tone_lint_rules.json**  
  Tone linting rules to flag condescension, hype, jargon, and structural issues.

- **persona_and_tone_critic.rewrite_patterns.json**  
  Rewrite patterns (defluffing, executive simplification, CFO email fit, Sales Engineer nuance, CIO LinkedIn fit).

- **persona_and_tone_critic.scoring_rubric.json**  
  Scoring rubric with weights, deductions, pass/fail gates, and aggression/hedging meters.

## How to Use
1. In the **Custom GPT Builder**, paste the system prompt from `persona_and_tone_critic.main.json` into the Instructions section.  
2. Upload all five JSON files as reference documents so the GPT can pull persona data, tone rules, rewrite patterns, and scoring rubric.  
3. Use the conversation starters included in the main JSON (e.g., *“Critique this as a CIO-level LinkedIn post”*).  
4. Inputs: Provide draft text, target persona, and channel.  
   Outputs: Critique summary, scores, redlines, clean rewrite, and rationale.  

## MVP Features
- Persona JSONs  
- Tone lint rules  
- Five rewrite patterns  
- Scoring rubric with pass/fail gates  

## Example Conversation Starters
- Critique this as a CIO-level LinkedIn post  
- Rewrite for sales engineers without losing nuance  
- Refit this blog into a no-fluff email to CFOs  
- Assess aggression vs hedging and rebalance the tone  

---

Created by Will Kelly
