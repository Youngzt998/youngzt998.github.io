---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: home
title: ""
---

# **Biography** 

My name is pronounced [Tzi-Teng Young]. I am a PhD candidate in the [PLSE Group](https://scs.gatech.edu/programming-languages-software-engineering) at **[Georgia Institute of Technology (GT)](https://www.gatech.edu/)**. I'm fortunate to be advised by Prof. [**Vivek Sarkar** ](https://vsarkar.cc.gatech.edu/), John P. Imlay, Jr. Dean of the College of Computing. My current research areas are **compilers** and **formal verification (software correctness)**.

I also completed a total of one year of industry internships during my PhD: 

- I worked with the research team lead by Dr. [**Daniel Kröning**](https://www.kroening.com/) and Dr. [**Sean McLaughlin**](https://www.linkedin.com/in/mclaughlins/) at **Amazon Web Services (AWS)**' [Automated Reasoning Group](https://www.amazon.science/research-areas/automated-reasoning) & [Annapurna Labs](https://www.aboutamazon.com/news/aws/take-a-look-inside-the-lab-where-aws-makes-custom-chips), working on realistic compiler for AI Accelerator (algorithm design for [**AWS Neuron**](https://aws.amazon.com/ai/machine-learning/neuron/) & Trainium backend) and their verification using ***[Lean 4](https://github.com/leanprover/lean4) proof assistant***. 

- I worked with Pytorch & Triton compiler team at **Meta Platforms, Inc.**, contributing to the open source **[Triton](https://github.com/triton-lang/triton)** **tensor language/compiler** and provided both engineering supports on debugging feature and research supports towards numerical correctness aware compiler performance. I'm fortunate to be mentored by excellent staff engineers [**Puyan Lotfi**](https://github.com/plotfi) (2025) and [**Nicholas Riasanovsky**](https://www.linkedin.com/in/njriasanovsky/) (2026).

Before joining Georgia Tech, I spent my undergraduate time at **[Shanghai Jiao Tong University (SJTU)](https://www.sjtu.edu.cn/)**, major in Computer Science and minor in Music. I was advised by Prof. **[Qinxiang Cao](https://dblp.org/pid/141/1017.html)** for Bachelor Thesis and worked on ***compiler correctness*** and ***mathematical logic*** in the ***Coq proof assistant (now renamed to [Rocq](https://rocq-prover.org/))*** . Prior to that I studied in Prof. **[Xiang Yin](http://xiangyin.sjtu.edu.cn/)**'s' group and worked on ***automata theory*** under control problems as my first academic research and achieved my first publication.

Here is my **[CV](./cv/CV_ZitengYang.pdf)**, [**LinkedIn**](https://www.linkedin.com/in/ziteng-yang-a149181b5/), and [**Twitter**](https://twitter.com/_ziteng_yang_).

# **Research**

My current focus (PhD Thesis) is improving methods for **<u>compiler correctness</u>** in different angle, especially using *[formal verification](https://en.wikipedia.org/wiki/Formal_verification)* through *[proof assistant](https://en.wikipedia.org/wiki/Proof_assistant)*.

**Compiler Correctness for Modern Parallelism(my PhD Thesis)** 

- **[GPU Compiler]** **[Ongoing]** **Compiler Correctness for Tensor Language**
- **[CPU Compiler]** **[[OOPSLA'24](./papers/oopsla24/oopsla24-final.pdf)] Verified Instruction Scheduling**: Achieved **<u>the first ever</u>** <u>fully verified</u> instruction scheduling passes in a formally verified compiler. Further exploration are into verified inter-block scheduling. 
- **[Intern@Amazon] [Accelerator Compiler] Verification for Realistic AI Accelerator Compilers** 
- **[Intern@Meta] Performance-aware numerical correctness for GPU kernel compiler**
- **Q:** How do we ensure *what we proved correct is the correctness we want*, i.e. that the formal semantics specification of C (source language) and assembly/machine language (target language) in CompCert is exactly correct w.r.t. their language design? 
  - This question is even more significantly necessary after 2026, when  
  - A: For compiler only, reviewing the code of & testing the behavior of a  [reference interpreter](https://compcert.org/doc/html/compcert.cfrontend.Cexec.html) verified to follow the semantics is all we need ([existing work](https://dl.acm.org/doi/10.1145/2594291.2594334) can be found). The assembly semantics is already proved to simulate the C semantics.

- **General Q:** Correct-by-construction verification using proof assistant guarantees total correctness (unbounded) but requires heavy proof work and much harder to scale, while translation validation via bounded model checking of compiler passes like [Alive2](https://dl.acm.org/doi/10.1145/3453483.3454030) is automatic, algorithm independent and works on real-world scenario, but only provide *bounded* guarantee. Should we desire both advantages in one method?
  - After 2026, the revolution of AI changes too much the way we think of this question


# **Publications**

<u>Compiler Correctness:</u>

- Something incoming about a fundamental issue of compiler correctness theory!

- Something incoming about compiler verification on GPU tensor compiler 2026 winter or 2027!

- Something incoming about compiler verification on AI accelerator 2026!

- (under review) **Ziteng Yang**, Nicholas J. Riasanovsky, Warren Deng, Vivek Sarkar. 2026. Taming Bitwise Behavior in GPU Kernels with Tensor Core: Black-Box Reconstruction, Compiler Enforcement, and Static Verification 

   [[arXiv](https://arxiv.org/abs/2609.11356)]

- **Ziteng Yang**, Jun Shirako, and Vivek Sarkar. 2024. Fully Verified Instruction Scheduling. Proc. ACM Program. Lang. 8, **OOPSLA**2, Article 299 (October 2024), 26 pages.

  [ [DOI](https://doi.org/10.1145/3689739) l [PDF](./papers/oopsla24/oopsla24-final.pdf) l [Slide](./papers/oopsla24/oopsla24-slides.pdf) ]

<u>Automata Theory:</u> 

- **Ziteng Yang**, Xiang Yin and Shaoyuan Li. “Maximally permissive supervisor control of timed discrete-event systems under partial observation,” in 21st **IFAC** World Congress, 2020.  

  [ [DOI](https://doi.org/10.1016/j.ifacol.2020.12.2318) l [PDF](./papers/IFAC2020/IFAC2020-Final-Full.pdf)  l  [Slide](./papers/IFAC2020/IFAC2020-Slides.pdf) l  [Video Report](https://youtu.be/GtbxR_OKfXU) ]

# **Teaching Experience**

- **Teaching Assistant** for *CS6390@GT: Programming Languages*, 2023 spring, by [**Vivek Sarkar**](https://vsarkar.cc.gatech.edu/)
  - The foundational principles of programming languages
- **Teaching Assistant** for *CS4510@GT: Automata and Complexity*, 2022 fall, by [Joseph Jaeger](https://faculty.cc.gatech.edu/~josephjaeger/)
  - Intro to Compatibility: regular language and DFA/NFA, context-free language and PDA, Turning Machine, P/NP/co-NP., L/NL, co-NL 
- **Teaching Assistant**  for *MA208@SJTU: Discrete Mathematics (IEEE/AI Honor Class)*, 2020 fall, by [Qinxiang Cao](http://jhc.sjtu.edu.cn/people/members/qinxiang-cao.html) .
  - First-order Logic (proof, semantics and soundness), Set Theory as foundation of Mathematics
- **Teaching Assistant** for  *MA239@SJTU: Discrete Mathematics (Zhiyuan Honor Class)*, 2020 fall, by [Xiang Yin](http://xiangyin.sjtu.edu.cn/).
  - Deductive Logic, Graph Theory, Set Theory



# **Misc**

- My Erdős Number is 4: [me](https://dl.acm.org/doi/10.1145/3689739) -> [Vivek Sarkar](https://ieeexplore.ieee.org/document/842294) -> [Nimrod Megiddo](https://dl.acm.org/doi/abs/10.1145/174652.174661) -> [Noga Alon](https://onlinelibrary.wiley.com/doi/10.1002/jgt.10032) -> Paul Erdős

- My hometown is [**Chongqing**](https://youtu.be/yzl4jc9E5GU?si=DSd5Imm1ZIIlUgCE), the Night City of China, a city built on mountains. Do pay a visit.

- I'm a **cat** person. Here's [my cat](https://youngzt998.github.io/mycat/).

- I'm **tennis** lover since high school, skills ~ 3.5+ by NTRP

  - also badminton, confident to say pretty good

- I can play the MOBA E-sport *League of Legend*,  but only ranking Emerald   : ( 

- Part-time INTP

  

  

