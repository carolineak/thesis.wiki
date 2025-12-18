Copilot with enterprise data protection (UCPH license), https://copilot.microsoft.com   
Chatgpt 4.0, chatgpt.com  

1) Purpose (what did you use the tool for?)
- I used GAI to generate repetitive code in the implementation and clean writing the report.

2) Work phase (when in the process did you use GAI?)
For my implementation:   
- When implementing linear algebra in C, it can be necessary to print a lot of matrices when debugging. I used copilot in VS Code to generate the loops for printing the matrices/vectors readable.
- When calling BLAS functions, you have to set a lot of arguments and copilot was sometimes also helpful filling these out. However, sometimes they were filled out wrong. 
- When generating the synthetic test matrices, there was also some repetitive code that I used copilot to generate. I came up with the limited amount of synthetic test matrices i used myself, but had I been in need of more test cases, it could have been smart to make GAI generate these as well. 
- I also tried to see if copilot was able to generate code with the correct logic for the LU factorisation, but the generated code was not ideal and discarded.  
- I also asked chatgpt for high-level advice, and I would say that some of it sparked some good ideas while others did not make that much sense.    
- I also used GAI to help me generate python scripts for parsing experiment results and formatting plots and tables. 
For my report:   
- For the more descriptive parts, I usually wrote a draft with all my thoughts and points without having to explicitly having to make it "sound good". A prompt the chatgpt could then sound like: "I have written a draft to a section about my first version of implementing sparse LU. I would like you to help clean write the wording and flow, but do not change the points and arguments of the text or the overall structure. Here is the draft: ..."
- I found the output less good when trying to write the theoretical, more math-loaded sections.

3) What did you do with the output? (including any editing of or continued work on the
output)
For my implementation:   
- I checked that I agreed with the generated code. Would I have written the same? 
- Most of it was deleted again though, for it was mainly used for debugging printing. 
- The high-level code advice might have sparked some ideas, but that is hard to quantify. 
- The python scripts were used to generated tables and plots. 
For my report:   
- Most of the output was very close to my original draft, so I often ended up with a mix depending on which wording I preferred. 