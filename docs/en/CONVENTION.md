🚀 Git Collaboration Strategy

> **Language:** [한국어](../../CONVENTION.md) | English

## 1. Commit Message Convention

feat: Add feature   
fix: Fix bug   
refactor: Improve code  
merge: Merge branch  

## 2. Branch Structure

Tailored to the characteristics of a small team (3 members),
we used a lightweight and simple branching strategy.

main   
feature/*   
fix/*  


1) main — Final deployment branch   
Always maintains the latest working version.  
Operated so that merges occur only after PR review.   
main



2. feature/ — Feature addition branch*   
Developed by splitting into feature units and merged into main upon completion.   
feature/login   
feature/chat-engine   
feature/rag-core  


3) fix/ — Short-lived bug fix branch*   
Used when unexpected errors or urgent fixes were needed.   
fix/login-error   
fix/inventory-null   
fix/rag-timeout
