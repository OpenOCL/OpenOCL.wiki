# Optimal controls framework documentation

## The Var class
The Var class is the basic structure to retrieve, store, modify structured optimization variables.
It can be constructed as follows:

`x = Var()             % create an empty unnamed Var`

`x = Var('x')          % create an empty named Var`

`x = Var('x',[5,4])    % create a named variable with dimension [5,4]`

`x = Var(eye(4),'x')   % create a name variable with dimension [4,4] and assign identity value`