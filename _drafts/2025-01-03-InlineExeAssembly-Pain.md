---
layout: post
title: "God I fucking hate Inline-ExecuteAssembly"
permalink: /posts/InlineExecAssembPain/
date: 2025-01-3 10:00:00 +0000
---

Notes for saif:
- make an expansion of this post
  - https://detect.fyi/exploring-execute-assembly-a-deep-dive-into-in-memory-threat-execution-60adc61aef8
- Expand on sideloading
- expand on inline-Execute assembly
- references
  - https://www.geeksforgeeks.org/common-language-runtime-clr-in-c-sharp/
  - https://thewover.github.io/Introducing-Donut/

### Ever wonder what the fuck is execute assembly?

### DISCLAIMER

This post is Half Educational Half Entertaining


## Educational part
### What is Execute Assembly? 

runtime https://dbpedia.org/page/Runtime_(program_lifecycle_phase)

What we need to do first before anything is understand afew important concepts of .NET

#### CLR (Common Language Runtime)
It essentially is responsible for managing 


## Results

- At every startup machine accounts will request a TGS for CIFS
- Requesting a TGS using as a user/machine account (as expected) leaves a TGT & a TGS
- Only times a machine account requests for cifs or any TGS would be due to a delegation and/or startup
  - Side note: 
    - it leaves a transited service field in the logs generated
