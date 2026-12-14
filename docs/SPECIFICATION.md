# Specification: Document Hash Registry

> Write this **before** any code. Answer each prompt in your own words. Where you are unsure, write down the question; working it out is part of the exercise. Delete these guidance notes when you finish.

## 1. Purpose

*In two or three sentences: what does this contract do, for whom, and why would they trust it?*

## 2. Actors

| Actor | Who they are | What they can do |
| --- | --- | --- |
| Submitter | | |
| Verifier (anyone) | | |

*Is there an owner or administrator? Should there be? Justify your answer.*

## 3. Requirements given in the framework

These come from the framework and are fixed. Restate each one precisely, in your own words, so it can be tested.

| ID | Requirement | Your precise wording (testable) |
| --- | --- | --- |
| FR1 | Register a hash once | |
| FR2 | Reject duplicate registrations | |
| FR3 | Look up the submitter and timestamp of a hash | |
| FR4 | Emit an event on registration | |
| FR5 (optional) | Batch registration | |

## 4. Design decisions

Answer each, with your reason.

1. **What data is stored for each hash?** List the fields and their Solidity types.
2. **What data structure holds the records?** (Hint: think about how a lookup by hash should work.)
3. **How do you tell whether a hash has already been registered?** What is the default value of an unset entry?
4. **What should happen if someone submits the zero hash (`bytes32(0)`)?**
5. **What does the event contain, and which fields are `indexed`?** Why those?
6. **Which custom errors do you need?** Name them and say when each is raised.
7. **Optional batch function:** if one hash in the batch is a duplicate, should the whole batch fail, or should it skip that one? What are the trade-offs?

## 5. Function list

| Function | Visibility | State-changing or view | Inputs | Outputs | Reverts when |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

## 6. What this contract does not do

*List the limits honestly. For example: does a registration prove who wrote the document? Does it prove the timestamp is exact?*

## 7. Test plan

Write the list of tests **before** writing the tests. One line each.

| Test name | What it proves | Requirement |
| --- | --- | --- |
| | | FR1 |
| | | FR2 |

## 8. Open questions

*Anything you need to research or ask your tutor.*
