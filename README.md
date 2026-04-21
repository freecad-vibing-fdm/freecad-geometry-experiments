
# FreeCAD Cylinder Axis Experiments  
*(vibe-coded, learning out loud)*

## What this is

This repository is a public thinking space for exploring how to extract meaningful geometric information from FreeCAD — specifically the center/axis of cylindrical faces — while vibe coding with LLMs.

It is not a polished library.  
It is not authoritative.  
It is honest.

The goal is to show that you can make useful things in a complex system like FreeCAD without being an exceptional programmer or fully understanding the application’s internal architecture — as long as you’re willing to experiment, observe, and revise.

---

## Why this exists

When working with CAD geometry, it’s very easy to get numbers that look right but describe the wrong thing.  
Even worse: you can get two different scripts that agree with each other and are still wrong.

This repo documents that process.

Some of the code here:
- works only for external (“rod”) cylinders
- fails for internal cylinders (holes)
- is kept intentionally, because understanding why it fails is more valuable than pretending it never existed

The mistakes are part of the lesson.

---

## About the vibe-coding approach

Most of the code here was developed by:
- asking LLMs questions
- pasting generated code into FreeCAD
- observing what actually happened
- revising the questions, not just the code

I don’t claim to be teaching vibe coding — I’m documenting it in the open, so others can see:
- what worked
- what broke
- what assumptions were hidden
- how understanding emerged incrementally

If you’re curious about using LLMs as a thinking partner rather than a code vending machine, this repo may still be useful even when the code isn’t.

---

## Important limitation (read this)

Some scripts in this repository only work for external cylindrical faces.

They fail for holes because they assume:
- a particular relationship between face orientation and material direction
- that the surface normal points “outward” in a meaningful way

For internal cylinders, that assumption is false.

This is not a bug that was “fixed and forgotten” — it’s a geometry lesson, and the code that demonstrates it is preserved on purpose.

---

## What to expect if you read the code

- Incomplete understanding, clearly labeled  
- Comments that explain why something is done, not just what is done  
- Multiple approaches to the same problem  
- A preference for geometric probing over trusting reported parameters  

If you’re looking for a drop-in solution: this probably isn’t it.  
If you’re trying to understand how to think your way through CAD geometry: welcome.

---

## Evolving repository

This README (and the code) will change as understanding improves.  
Early confusion is not cleaned up — it’s documented.

That’s intentional.

---

Drafted with the assistance of Microsoft Copilot.
