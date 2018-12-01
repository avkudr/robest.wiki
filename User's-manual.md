### Content
***

* [Tutorial](#tutorial)
    * [1. Creating a project and adding a library](#part1)
    * [2. Preparing the dataset](#part2)
    * [3. Initialization and choose the parameters](#part3)
    * [4. Solving and analysis the results](#part4)

* [Library description](#description)
    * [Source](#source)
    * [Fitting subclasses and tests](#tests)



### Tutorial <a name="tutorial"></a>
***
This tutorial demonstrates the basic principles of working with the library using the example of fitting a straight line from some data set.

In this example we use *CMAKE* to build a project. 

#### 1. Creating a project and adding a library <a name="part1"></a>

First of all, create a folder of `/robestExample` which will contain all the necessary elements for building the project, namely, a `CMakeLists.txt` and a `/source` folder with the source code of the project. 

Secondly you need to clone the repository Robest and add it to the `/robestExample/source`  folder the main library file `robest.hpp`  and the folder containing the implementation of the line fitting algorithm from `/robest/tests` .

Now you can proceed to filling out `CMakeLists.txt` and writing the source code of the project. Content `CMakeLists.txt` is as follows:

    cmake_minimum_required(VERSION 2.8 FATAL_ERROR)
    
    project(robestApp CXX)
    
    set(CMAKE_CXX_STANDARD 11)
    
    set(CMAKE_BUILD_TYPE Debug)
    
    include_directories(${PROJECT_SOURCE_DIR}/example)
    
    add_executable(robestApp 
    example/robestApp.cpp
    example/LineFitting/LineFitting.hpp
    example/LineFitting/LineFitting.cpp)


The project source file name will be `robestApp.cpp`. 

#### 2. Preparing the dataset <a name="part2"></a>

The goal of our small project will be to identify a straight line based on a set of fixed data presented in the form of a Excel table. 

In Principle, the original data format may be any one that C++ can work with. However, the structure of the data should be as clear as possible. In our case, the data are presented as a table with the coordinates of the points in the Cartesian system (Fig. 1).

<p align="center">
<img src="https://github.com/avkudr/robest/wiki/images/Figure_1.jpg" width="65%">
</p>
<p align="center"> <i>Fig. 1.: Dataset of points </p>

Visually, it is noticeable that among the general set of points, we can distinguish a group that follows a certain linear law, and the goal of the line fitting algorithm is to determine this law. In other words, it calculates the most appropriate parameters **a** and **b** for the function of the following form:

<p align="center">
<i>y(x) = a ⋅ x + b
</p>

#### 3. Initialization and choose the parameters <a name="part3"></a>

- **Include the libraries**

Now let's move on to filling in the project source file. And first we will include all the necessary libraries:

    #include <sstream>
    #include <string>
    #include <fstream> 
      
    #include "LineFitting/LineFitting.hpp" 

The first three libraries will be needed to read data from an Excel csv file, and the last library gives access to the use of the lineFitting subclass.

- **Read the data**

The next step is to describe the main function of the project. It can be divided into several main parts. In the first part, we create two empty vectors x and y, and fill them with the appropriate values from the file.

    int main() 
    {
        //---------------------------------------------------------------
        // Part 1: Reading the data.-------------------------------------
        //---------------------------------------------------------------
    
        std::vector<double> x;  
        std::vector<double> y;
    
        std::ifstream file( "/home/mark/DatasetOfPoints.csv" );
        std::string line = "";
        std::string value = "";
    
        while (getline(file, line))
        {
            value = "";
            for (int i = 0; i < line.size(); i++)
            {
                if (line[i] == ',' && i != 0) 
                    x.push_back(atof(value.c_str())); 
    
                if (i == line.size() - 1 && i != 0) 
                    y.push_back(atof(value.c_str()));
    
                line[i] != ',' ? value += line[i]:value = "";   
            }
        }
        file.close(); 

- **Estimation problem initialization**

Now you need to initialize the estimation problem and transfer its prepared coordinates of points.

        //---------------------------------------------------------------
        // Part 2: Define estimation problem.----------------------------
        //---------------------------------------------------------------
    
    	LineFittingProblem * lineFitting = new LineFittingProblem();
    	lineFitting->setData(x,y);

- **Selection of parameters for the main algorithm**

As the main algorithm, we will use MSAK. At the input, this method accepts a pointer to the estimation function, a threshold value for determining the inliers, and also the number of iterations for which the model should be fitted.

As a pointer, we have already defined the fit of the `lineFitting`. The threshold value will be left at the default, which is 0.1. And to select the number of iterations, there are two ways:

*First way*: we can manually set the value of the number of iterations.

*The second way*: you can use the default value. It is calculated according to the following formula:

<p align="center"> 
<img src="https://github.com/avkudr/robest/wiki/images/Figure_2.jpg" width="20%">
</p>

<p align="center"> <i>Fig. 2.: Formula for calculating the number of iterations </p>

Where ***p*** is the probability of successful completion of the algorithm, ***w*** is the inliers ratio, ***n*** is the size of the data set.

It is worth noting that if the value of the number of iterations obtained as a result of automatic calculation will exceed 50000, the function `calculateIterationsNb` will return the value of 50000.

#### 4. Solving and analysis the results <a name="part4"></a>

- **Solving the problem**

In this part we decided, that we will use the function of automatic counting of iterations, then the third part of the main function will take the following form:

        //---------------------------------------------------------------
        // Part 3: Solve.------------------------------------------------
        //---------------------------------------------------------------
    
        robest::MSAC * MSACsolver = new robest::MSAC();
        MSACsolver->solve(lineFitting);    		// parameters by default

- **Analysis the results**

After solving the problem, it remains only to display the results:

        //---------------------------------------------------------------
        // Part 4: Get parametres of the model.--------------------------
        //---------------------------------------------------------------
    
        double res_k,res_b;
        lineFitting->getResult(res_k,res_b);
    
        std::cout << std::endl;
        std::cout << "Best model is: y = " << res_k << "*x + " << res_b;
        std::cout << std::endl;
        
        return 0;
    } 

As parameters, the algorithm returned two values. And now we can return to the Expel file and build the resulting model (Fig. 3)

<p align="center"> 
<img src="https://github.com/avkudr/robest/wiki/images/Figure_3.jpg" width="50%">
</p>

<p align="center"> <i>Fig. 3.: Demonstration of the result of the line fitting algorithm </p>


As we can see, the algorithm was really able to build a correcting model, despite the large number of outliers in dataset.

### Library description <a name="description"></a>
***
#### Source <a name="source"></a>

The source code of the library is located in the file "robest.hpp". It is very compact and its entire basic structure  is divided into two classes:

	class EstimationProblem

*The Estimation Problem* class is abstract, and includes blanks for future functions for estimating model parameters, loss functions, etc. This class is a template and is designed to separate the bodies of the main RANSAC algorithms from specific implementations of methods for estimating mathematical models.

	class AbstractEstimator

*The Abstract Estimator* class is a base in the library, all subclasses implementing RANSAC algorithms are inherited from it. Also it includes the entire list of methods that are the same for each algorithm.

At the moment, the library has 3 main algorithms implemented, they are presented in the form of subclasses:

	class RANSAC : public AbstractEstimator
	class MSAC : public AbstractEstimator
	class LMedS : public AbstractEstimator

Since these subclasses are also abstract, this makes it impossible to instantiate them. In order to be able to use them, first of all it is necessary to define all virtual methods of the class `EstimationProblem`.

#### Fitting subclasses and tests <a name="tests"></a>

In addition to the source code, which is the main body of the library, in the tests folder you can find several examples for implementing the fitting algorithms:

	class LineFittingProblem : public robest::EstimationProblem
	class CircleFittingProblem : public robest::EstimationProblem
	class SphereFittingProblem : public robest::EstimationProblem
	class PlaneFittingProblem : public robest::EstimationProblem

These subclasses are inherited from the `EstimationProblem` class, but unlike it, they are not abstract because they include the definition of its virtual methods. The implementation of these methods depends on the subclass, and in particular on the geometric shape being fitted.

It is worth noting that these implementations of the fitting algorithms are not the only ones, some parts can be changed in accordance with the requirements of the project.

To test the fitting algorithms, we use Google tests. To get acquainted with the basic principles and features of these kinds of tests, read the documentation (link).
 