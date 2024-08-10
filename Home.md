An image is a rectangle containing n = l × h (black or white) pixels. This rectangle is modelled as a binary matrix of the same dimension. The problem can be written as the minimization of a degree-4 polynomial of binary variables where each variable represents a pixel. The coefficients of the monomials are indicative of how likely a configuration is to appear in the sharp base image. The size of the instances is l × h = 10 × 10 and l × h = 10 × 15, or in the polynomial formulation the number of variables is 100 and 150. 

Description of the format :<br/>
degree number_of_variables number_of_monomial<br/>
for each monomial<br/>
degree var1 var2 .....  coefficient<br/>