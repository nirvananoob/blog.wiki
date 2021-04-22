During the reinvent 2020 AWS announced that S3 deliveries the strong read-after write consistency without sacrificing performance. However the public announcement confused a lot of people including me. The question is whether it contradicts with CAP theorem. 

Don't have time to dive deep into the question yet(I promise it will be the second page), it inspired me to learn about CAP since I've heard too many people mention about it and quote it too frequently(again, including me even though I think I didn't complete understand the theorem).

Then I came across the interesting blog from Jacob Gabrielson talking about the same problem: https://blogs.amazon.com/users/jacob/archive/2010/05/too-much-cap.html.

So the key take away is:
1. Main problem is it  focuses everyone on a consistency/availability tradeoff, resulting in a perception that the reason why NoSQL systems give up consistency is to get availability. But this is far from the case.

2. CAP should really be PACELC —- if there is a partition (P) how does the system tradeoff between availability and consistency (A and C); else (E) when the system is running as normal in the absence of partitions, how does the system tradeoff between latency (L) and consistency (C)?  
As example, DynamoDB sacrifices consistency for latency under normal operation and also give up consistency upon partition.

