# AILibs

AILibs is a collection of Java libraries and tools related to automated decision making. Besides, it is also home of the current version of the AutoML tool ML-Plan ([Repository](https://github.com/fmohr/AILibs/tree/master/softwareconfiguration/mlplan), [Paper](https://t.co/QrdfLZEcHM)). It currently consists of two major building blocks:

* JAICore (Java AI Core) is a collection of projects with basic general purpose AI algorithms in the area of logic reasoning, heuristic search, and machine learning
* sofwareconfiguration is a collection of projects related to automatically configuring software systems. Here, we also maintain the code for our AutoML flagship tool ML-Plan ([Repository](https://github.com/fmohr/AILibs/tree/master/softwareconfiguration/mlplan), [Paper](https://t.co/QrdfLZEcHM)).

## JAICore

JAICore is a modular library consisting of multiple projects which can be referenced as needed. At the moment JAICore is structured into the following sub-projects:

* jaicore-basic
* jaicore-concurrent
* **jaicore-experiments** provides a basic framework for running experiments on a distributed system with multiple nodes (aka. cluster). Via a properties file a cross-product grid for these experiments can be defined. Based on an SQL database, an experiment table is automatically generated, and an invocation frame is provided providing the variable values for a single experiment which in turn can then be executed. Due to key indices in the experiment table, the different jobs are automatically and uniquely scheduled across the nodes.
* jaicore-graph
* jaicore-graphvisualizer
* jaicore-logic
* jaicore-math
* **jaicore-ml** is a broad spectrum project providing utilities as well as an entire library for machine learning applications. This includes datastructures, measures, evaluators, and algorithms for various learning problems.
* jaicore-planning
* jaicore-processes
* jaicore-search
* jaicore-services