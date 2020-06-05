Welcome to the CB-IDAU wiki!

# What's CB-IDAU
CB-IDAU is one of test case prioritization methodology. This methodology is implemented based on IDAU method. This previous study IDAU was proposed as test case extraction methodology in black box test. This methodology steps are as follows:
- Extract function from the external design documents
- Extract data store from the external design documents
- Create a set of combination of two function shared same data store
- Consider CRUD operation from each function to shared data store
- Mapping to the following CRUD matrix table
- Extract test cases based on CRUD matrix rule
IDUA is document base and manual operation to extract test cases. On the other hand, our CB-IDAU attempts to automatically extract test cases from source code using Call Graph Analysis, Control Flow Analysis, Graph Search Algorithm and Three address Code JIMPLE Operand rule set as Intermediate language to detect CRUD operation easily.

# Overview of CB-IDAU
CB-IDAU steps are as follows:
- ByteCode creation by compile target program files
- JIMPLE code creation as an Intermediate three-Address code
- Extract all classes, method and field Information
- Call Graph creation from JIMPL
- Control Flow Graph Creation from JIMPL
- Searching Shared Data
- CRUD information annotation by mapping rule
- Identify CFG paths regarding shared Data with CRUD information
- Identify CFG paths related to shared data
- Extract test cases
This repository CB-IDAU implementation is consisted of each step batch program. For example, Call Graph Creation step is implemented by "CallGraphCreator.java" class and Control Flow Graph creation step is implemented by "CFG_PathDetector". Therefore, even if our target application size too huge, we execute our analyzation step as each isolated batch processes. It means that it's easy for us to do scale out execution of CB-IDAU implementation on multi core machine or cloud container infrastructure.

CB-IDAU is implemented by Java and analysis target applications are limited by Java application. Because our implementation use "Soot" which is famous java byte code analysis open source library.

# Tutorial
TODO

# Sample Project and Data
TODO


