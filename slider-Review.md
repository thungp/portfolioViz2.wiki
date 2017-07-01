Ref:
* (a) Implementation 1: http://thematicmapping.org/playground/d3/d3.slider/
* (b) Implementation 2: https://bl.ocks.org/mbostock/6499018
* (c) Implementation 3: http://sujeetsr.github.io/d3.slider/
* (d) http://softeng.oicr.on.ca/jeffrey_burt/2017/01/16/d3-brush/  (D3 to D4) defensive coding strategies.


1. Implementation 1 Review [ref (a)]
Pro:
a) visually looks good. 

Con:
a) Found reference to d3v3.  May need to modify to make it work with d3v4 which is what we are currently using. 
b) Attempted example, with #slider6, and get TypeError d3.rebind is not a function in d3.sldier.jss:422

code currently depends on d3. 
May need to fork code and apply to make it work.

2. Implementation 2 Review [ref (b)]
Pro:
a) From Mike Bostock (implementer of D3)
b) Based on d3.v4

Con:

a) Implementation looks like it could use some wrapping into a more simplied api.

3. Implementation 3 Review [ref (c)]
Pro:
con:
a) based on d3.v3
