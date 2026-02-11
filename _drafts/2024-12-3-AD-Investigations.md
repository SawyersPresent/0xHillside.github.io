---
layout: post
title: "Just a Day in a domains world"
permalink: /posts/A-D(ay)-in-a-domain/
date: 2024-12-3 10:00:00 +0000
---


### Ever wonder what it would be like to be a workstation?


### DISCLAIMER

This post essentially looks at the normal behaviour of an Active directory domain. This was with the assistance of a (overworked, underpaid) and good friend of mine saja.



## Test cases

Test case 1:

- SPN request permissions only available to only the user
  - check how it looks like if the user uses the TGS from wireshark

- only a machine can request SPN
  - check how it looks if the user uses the TGS
  - check how it looks like if the machine account uses the TGS from wireshark
- Other things to checkout
  - How often does a workstation request TGS's? & What/How often do they get generate? 
  - How many tickets are generated when a user requests a TGS


## Results

- At every startup machine accounts will request a TGS for CIFS
- Requesting a TGS using as a user/machine account (as expected) leaves a TGT & a TGS
- Only times a machine account requests for cifs or any TGS would be due to a delegation and/or startup
  - Side note: 
    - it leaves a transited service field in the logs generated
