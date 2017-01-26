# Jonas' Optimal control framework
This little wiki will provide documentation, tutorials, and examples for the optimal control framework. 

## Installation
* Get the newest CasADi version for Matlab and follow the installation instructions on their page: [CasADi](https://github.com/casadi/casadi/wiki)
* Add the main CasADi directory to your Matlab path, not including subdirectories.
* Clone the git repository or get the latest release from here: [code releases](../../releases).
* Extract the release to a folder on your hard drive.
* In Matlab, add the main directory containing the Startup script to your Matlab path, not the subdirectories.
* Go to the Example directory, and run the Example script.

## Project structure
* 

## Defining a system model
* Look at the ExampleModel in the Example folder.
* The system is implemented by deriving from the Model class.
* You need to implement the two methods setupVariables and setupEquation.

### setupVariables
* The setupVariables class method is for defining the system variables.
* You can create state, control and algebraic variables using the class methods: addState, addAlgState, addControl.
* They have the following signature with no return values:  
    addState(id,size)  
    addAlgState(id,size)  
    addControl(id,size)  
* Every variable needs to have a unique id.
* The size is given as a 2 dimensional matrix e.g. addState('p',[3 1]) to create a 3d vector p.
### setupEquation
* The setupEquation method is for defining the system equations.
* Is take 4 input arguments of type Var: state, algState, controls, parameters.
* The Var class provides useful methods to access the content of variables (see description of Var below).
* Get the value of the 3d position state variable p by: state.get('p').value.
* (In future releases it will not be necessary to explicitly state the value attribute and you will be able to use the shorthand notation: state.p)
* 

*** Defining an optimal control problem (OCP)

*** Accessing variables, initial guess, and solution


