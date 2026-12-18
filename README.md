# CCPROG1 Machine Project
GitHub Repository for Machine Project in CCPROG1 Course from CCS in DLSU from Term 1 AY 2024-2025
- This Program is Made in Visual Studio Code and Compiled and Run in Dev-C++  

**To Compile**: `gcc -Wall MachineProject.c`  
**To Run**: `a`

## Project Specifications

#### Background:

In Transformers, the inhabitants called Cybertronians are powered by Energon. It is their power source. Soundwave is a character who can create Energon Cubes for his team. Energon Cubes are what they consume in order for them to continue functioning. It is already after the war for Cybertron and all is at peace but there is still a need for Energon Cubes. Soundwave has decided to help his fellow Cybertronians and produce the cubes in exchange for Energon. He has a goal to earn 1,000,000 Energon in order for him to comfortably survive and continue to produce Energon Cubes.  

Soundwave starts with an initial 10,000 Energon.  

Mechanics:
- **Generating Energon Cubes** – At the start of each week(Sunday), Soundwave produces
Energon Cubes. The amount of Energon required to produce cubes is different each
start of the week since Soundwave is already way past his prime(getting old). The
amount of Energon can cost as little as 80 to a maximum of 120 Energon to be able to
generate 1 Energon Cube. He is only able to generate cubes in stacks of 10 so if the cost
is 90 Energon, generating 1 stack will cost 900 Energon. A confirmation will be displayed
after entering the amount of stacks to be produced. If they choose no(n), then they will
be asked again how many stacks would they want to produce.  

&emsp;**NOTE: He does not have the ability to generate a single cube. It must always be per
stack (10 cubes)!**

- **Expiring Energon Cubes** – The generated cubes **expire at the end of the 7th day
(Saturday)**. Meaning if you do not sell it before the end of Saturday, it will have gone to
waste.  

- **Earning Energon** – A nearby store owned by Swindle, buys Energon Cubes in exchange
for Energon. Throughout the week, his buying price changes daily depending on the
Energon Surge Trend.  

&emsp;&emsp;**NOTE: He buys only by the stack! He does not buy single cubes!**  

- **The Energon Surge Trends are as follows:**  

  -  **Scrap trend** – Prices for the week of this trend will have a minimum of 20 energon and a maximum price equivalent to the generation cost -10 at the start of the week.  
  
  &emsp;&emsp;**Example:** If the cost to generate an Energon Cube was 90 Energon, the max price this trend can produce this week is 80. This means that you can only earn 800(80 x 10) Energon for a single stack.

  - **Nominal trend** – Prices for the week of this trend will have a minimum of 80 Energon and a maximum price equivalent to 105% of the generation cost at the start of the week.  
  
  &emsp;&emsp;**Example:** If the cost to generate an Energon Cube was 90 Energon, the max price this trend can produce this week is 94. This means that you can earn 940(94 x 10) Energon for a single stack.  

  - **Primus trend** – Prices for the week of this trend will have a minimum price equivalent to the generation cost at the start of the week and a maximum price of 400% of the generation cost of the start of the week.  
  
  &emsp;&emsp;**Example:** If the cost to generate an Energon Cube was 90 Energon, the max price this trend can produce this week is 360. This means that you can earn 3600(360 x 10) Energon for a single stack.  

  &emsp;**NOTE: Energon Surge Trends are random and not announced! This means that you can only know what the trend is by observing the how much Swindle will be offering to pay each day!**

- **End Goal** – Soundwave is targeting to **make 1 million Energon in 10 weeks!** The game will end after the 10th week whether or not he achieves this goal or not. A message congratulating him will be displayed if he makes the goal otherwise display a consoling message if he doesn’t before the program ends and terminates. The game will also end if you do not have enough Energon to produce 1 stack(10 pcs) of Energon Cubes! 

&emsp;&emsp;**NOTE: The game will continue even if Soundwave manages to make 1 million Energon before the end of the 10th week. The game should NOT end before the 10th week just because he already has 1 million Energon.**

- **BONUS: Recycle Old Energon Cubes (Optional)** – Instead of Energon Cubes expiring at the end of the week, they end up in the recycle pile. Recycled Energon Cubes can still be sold but only for 1/3 of the price that Swindle offers.

#### Source: *CCPROG1 Machine Project Term 1 AY2024-2025 Energon Cubes Production*