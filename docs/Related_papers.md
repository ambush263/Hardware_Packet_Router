1. **IPv4 and checksum RFCs.** The RFC Editor serves every RFC at `https://www.rfc-editor.org/rfc/rfcNNNN`, so RFC 791 is `https://www.rfc-editor.org/rfc/rfc791` and RFC 1071 is `https://www.rfc-editor.org/rfc/rfc1 it071`. I didn't search these two individually, but the URL pattern is the same one the BFD result used.

2. **LPM survey (Ruiz-Sanchez et al.).** The article surveys algorithms for efficient IP address lookup and starts by tracing how IP addressing evolved.
   - IEEE Network version: https://www.cse.sc.edu/~srihari/reflib/Ruiz-SanchezIN01.pdf
   - Author preprint: https://eurecom.fr/publication/658/download/ce-bierer-010301.pdf

3. **Gupta, Lin and McKeown, "Routing Lookups in Hardware at Memory Access Speeds".** It presents a pipelined hardware lookup that completes one route lookup per memory access, and it includes schemes for quick table updates.
   - https://typeset.io/pdf/routing-lookups-in-hardware-at-memory-access-speeds-1xpkmtqlt5.pdf
   - A word of warning for your board: its main scheme expands prefixes to 24 bits, which means a table of about 16 million entries. The Nexys 4 DDR's block RAM is only about 4.8 Mb (from my knowledge of the Artix-7 part), so you can't copy this design directly. Read it for the ideas, and note the memory-vs-lookup-speed tradeoff for your report.

4. **Deficit Round Robin (Shreedhar and Varghese).** DRR gets close to ideal fairness in throughput, needs only constant work per packet, and is simple enough to build in hardware.
   - Journal version (IEEE/ACM ToN, 1996): https://iqua.ece.toronto.edu/baochun/ece1771f/papers/deficitrr.pdf
   - Conference version: https://www.cs.bu.edu/faculty/matta/Teaching/cs655-papers/DRR.pdf
   - Original tech report: https://openscholarship.wustl.edu/cse_research/339

5. **Jain's fairness index.** It's on arXiv. Abstract page: https://arxiv.org/abs/cs/9809099 and PDF: https://arxiv.org/pdf/cs/9809099

6. **NetFPGA router.**
   - Easiest to open: https://courses.grainger.illinois.edu/cs598hpn/fa2019/papers/netfpga.pdf (Lockwood et al., an overview of the platform). It notes that students at Stanford built a working Internet router in eight weeks.
   - The paper I named earlier, "NetFPGA: Reusable Router Architecture for Experimental Research" (Naous et al., PRESTO 2008), is at https://www.academia.edu/145530486/NetFPGA, though Academia.edu may ask you to log in. Searching its exact title on Google Scholar usually finds a free PDF.
   - Teaching paper: https://typeset.io/pdf/netfpga-an-open-platform-for-teaching-how-to-build-gigabit-1j0rmj9mc2.pdf

7. **BFD (RFC 5880).** https://www.rfc-editor.org/rfc/rfc5880. The table of contents lists Timer Negotiation at 6.8.2 and Calculating the Detection Time at 6.8.4. Those two sections are the core of what you need, plus the state machine section.

**Optional but very relevant**

- **Tree Bitmap:** https://cseweb.ucsd.edu/~varghese/PAPERS/ccr2004.pdf
- **FIPL, an FPGA implementation of Tree Bitmap:** https://arl.wustl.edu/~jon.turner/pubs/2003/jsac03dt.pdf. It evaluates incremental update performance under full traffic load. That's the closest published work I found to your "live-updatable LPM table on reconfigurable hardware", so it's worth reading closely and citing in your related work. An earlier shorter version is at https://arl.wustl.edu/projects/fpx/references/infocom2002_fipl.pdf.