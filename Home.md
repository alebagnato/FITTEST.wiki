Welcome to the FITTEST wiki!
FITTEST Project's Software Home

FITTEST is an FP7 European research project no 257574 on Future Internet Testing, carried out in 2011 - 2013. This site is the home of the tools that together consitute the FITTEST Testing Tool Suite. The open source tools can be downloaded from here, the other proprtietary tools will be linked to the web of the owning company.

The FITTEST Testing Tool Suite consists of tools for:

    Continuous Testing - The FITTEST Integrated Testing Environment (ITE)
    Regression Testing - The Change Sensitivity Test Prioritization (CSTP)
    Graphical User Interface Testing - The Rogue User Testing tool (RU)
    Combinatorial Testing - (The CTE Profesional of B&M, CTD/Focus of IBM, and HHSA of UCL)
    Concurrency Testing - Contest of IBM 

The Project's Publications and other material can be found here
1. Continuous Testing: the FITTEST Integrated Testing Environment (ITE)

The FITTEST Integrated Testing Environment (ITE) for Continuous Testing is delivred as an integrated whole. Hoewever, individual componentes that make up the solution can be downloaded, installed and used separately.
Tools and Libraries

These are ITE components and other tools and libraries that we also provide individually. e.g. for usage in other tool.

    Logging and Reporting Tools 

Flash 	FlashLogger (automatic logger for Flash applications)
	FCC (code coverage tool for Flash applications)
PHP 	PHPLogger (automatic logger for PHP applications)
Java 	TrT (tool for compact and traceable logging)

    Instrumenter Tools 

Flash 	ABCI (ActionScript Byte Code Instrumenter)

    Oracle Tools 

	Haslog suite (a set of tools to process FITTEST logs and infer oracles)
	LOPI (Log-based pattern Inference tool)

    Model Inference and Transformer Tools 

FSM-based 	Logs2FSM (tool to infer Finite State Machine)
	XinputMiner (input domains miner)
	FSM2CT (FSM to Classification Trees transformer)
	CT2Selenium (Classification Trees to Selenium JUnit-tests transformer)
EFSM-based 	Logs2EFSM (tool to infer extended FSM)
	EFSM2Selenium (tool to generate Selenium tests from extended FSM)

2. Regression Testing - The Change Sensitivity Test Prioritization (CSTP)

Audit testing of Future Internet services differs from traditional regression testing because the testing budget is typically much more limited (only a very small subset of the regression test suite can be executed) and because the kind of changes that are expected in the service composition is known and quite specific. In fact, audit testing is used to check the proper functioning of a service composition when some external services change. Some adaptations of the service composition that are required to make the composition work are trivially detected at the syntactical level, by the compiler which will immediately report any interface change that needs adaptation on the composition side. It is only those semantic changes that do not affect the service API description (for example WSDL) that may go undetected and require audit testing. The FITTEST approach to test case prioritization for audit testing of services, called Change Sensitivity Test Prioritization (CSTP), is based on the idea that the most important test cases are those that can detect mutations of the service responses, when such mutations affect the semantics, while leaving the WSDL syntax unchanged.

Read more about the Change Sensitivity Test Prioritization (CSTP).
3. GUI Testing - The Rogue User Testing tool (RU)

Modern Graphical User Interfaces (GUIs) are large, complex and difficult to access programmatically which poses great challenges for their testability. The Rogue User is a technique that allows completely unattended testing of large and complex gui-based SUTs.

Read more about the Rogue user.
4. Combinatorial Testing

Combinatorial testing can be a very efficient and effective strategy for testing software systems. Given a System Under Test (SUT) with k parameters, t-way combinatorial testing requires all combinations of values of t (out of k) parameters be covered at least once, where t is usually a small integer. Consequently, if the test parameters are modeled properly, all faults caused by interactions involving no more than t parameters will be detected.
The CTE XL Profesional of B&M

The Classification Tree Editor (CTE) is a software tool for test design. It implements the Classification Tree Method presented by Grimm and Grochtmann.

Read more about the CTE XL Professional.
Focus/CTD of IBM

IBM Focus offers a Combinatorial Test Design (CTD) technique based on a Cartesian product based methodology and technology that assist in defining a complete and consistent test space for CTD.

Read more about the IBM FOCUS CTD.
HHSA of UCL

The HHSA hyperheuristic algorithm is a promising way to relocate CIT design intelligence from human to machine. It learns CIT strategies and provides a single generalist approach.

Read more about the UCL HHSA algorithm.
5. Concurrency Testing - Contest of IBM

Read more about the IBM Concurrency Testing.
Credits

Participating partners: Universidad Politecnica De Valencia, University College London, Berner & Mattner Systemtechnik, IBM Israel, Fondazione Bruno Kessler, Universiteit Utrecht, Softeam. 