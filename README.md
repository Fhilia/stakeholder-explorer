# Stakeholder Perspective Explorer

An interactive browser tool for exploring who gains and who loses when delivery robots share crowded sidewalks. It makes trade-offs visible and never declares a correct design.

Built for a group assignment in ENGR4960J (Global Engineering Ethics).

**Live demo:** https://fhilia.github.io/stakeholder-perspective-explorer/

<!-- Add a screenshot as docs/screenshot.png, then replace this line with: ![Stakeholder Perspective Explorer](docs/screenshot.png) -->

## What it is

One HTML file. No libraries, no server, no account. Open it in a browser and it works, even offline. Your progress is saved in your own browser and never sent anywhere.

## The case

A university campus and the surrounding neighborhood are about to host a fleet of autonomous delivery robots. They share the sidewalks with students, residents, shoppers and staff. The engineering team has two candidate designs:

| Design | Idea |
| --- | --- |
| **A. Shared Sidewalk** | Robots travel on the normal sidewalk at low speed, with sensors and a yield rule. Open all day. |
| **B. Dedicated Lane + Off Peak Hours** | Robots use a marked lane and are only allowed during low traffic hours. |

Neither design is neutral. Each one changes who can move freely, who is heard, who pays the cost and who earns the benefit.

## What you can do in it

The tool guides you through five actions, with a progress tracker:

| Action | What it does |
| --- | --- |
| 1. Identify stakeholders | Meet nine groups on an interactive sidewalk map (pedestrians, wheelchair users, blind or low vision pedestrians, elderly pedestrians, parents with strollers, couriers, shops, the robot company, campus management) and read what each needs, values and is entitled to |
| 2. Compare designs | View Design A, Design B and a side by side view with a score matrix (Access, Safety and comfort, Independence) |
| 3. Explore consequences | See benefits, harms, exclusions and conflicts between groups for each design |
| 4. Add missing stakeholders | Bring in an overlooked group (nearby residents, affected by noise) and see how the analysis changes |
| 5. Propose improvements | Build "My Design C" by changing lane width, robot speed, allowed hours, audible signals, priority zones and human override, and watch every group's score change live |

Also included:

1. **Save to my summary.** Write your own reasoning and collect it in a summary report you can print or save as PDF.
2. **Notes.** A notes panel for your own thoughts.
3. **Course ideas.** Chips that open a one sentence explanation of the course concepts the case uses (stakeholders, duties and responsibilities, case analysis procedure).
4. **Animations switch.** Turn the animated scenes on or off.

## How the scores work

Every total is built from three small scores (Access, Safety and comfort, Independence) for each stakeholder and design. In "Propose improvements", each control adds or subtracts points for each group relative to the base design, and totals are rounded and kept between -5 and +5.

**The scores are illustrative sample data for teaching, not measurements.** A few facts are marked with small source chips that point to a paper. Everything else is illustrative.

## What it cannot do

1. It cannot tell you which design is right. It only shows trade-offs.
2. It does not use real measurements, so the scores must not be used for real engineering decisions.
3. It cannot know about stakeholders nobody wrote into it, which is why step 4 asks you to add missing voices yourself.

## Run it

1. Open the live demo link above, or
2. Download `index.html` and double click it.

## Accessibility

1. Everything works with the keyboard.
2. Changes are announced to screen readers through a live region.
3. Animations can be turned off, and printing produces a clean report with only the summary.

## How it is built

Plain HTML, CSS and JavaScript in one file, with the fonts embedded so it works offline. All case content (stakeholders, designs, scores, sources) lives in one `DATA` object at the top of the script, so the tool can be reused for a different case by editing that object. State is autosaved to `localStorage`, and anything loaded from storage is validated first.

## AI statement

This program was built with AI assistance (vibe coding). The case and the scores are for teaching. Check any sourced fact against its paper before relying on it.