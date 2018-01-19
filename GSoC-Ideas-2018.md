# General

This documents provides an overview over ideas for projects from [Google Summer of Code 2018](https://summerofcode.withgoogle.com/). Every idea consists of a list of keywords representing the technologies you are most likely will get in touch with during the project. This does not mean you already have to be familiar with them, preconditions are listed separately. Getaviz is a very heterogenous project, containing different components which uses completely different technologies. The keywords will help you to find a project you are interested in, so you can work with the technologies you are enthousiastic about! Further, the focus of most projects can be shifted a bit according to your interests. Just talk to us! The following list gives you an overview which technologies we use in Getaviz: 
 
**Programming languages**

* [Java](https://www.java.com/de/)
* [Ruby](https://www.ruby-lang.org/)
* [JavaScript](https://www.javascript.com/)
* [Xtext](https://www.eclipse.org/Xtext/) and [Xtend](https://www.eclipse.org/xtend/)
 
**Visualization frameworks**
* [x3d](http://www.web3d.org/x3d/what-x3d) and [x3dom](https://www.x3dom.org/)
* [d3](https://d3js.org/)
* [react](https://reactjs.org/)
* [A-Frame](https://aframe.io/)
* [Unity](https://unity3d.com/)

**Hardware**
* [HTC Vive](https://www.vive.com)

**Databases**
* [neo4j](https://neo4j.com/)

# Ideas

## Generator

### Unity Output
* **Brief explanation**  
 Currently, 2D and 3D visualizations are generated in x3d and x3dom. Unfortunately they don't support HTC Vive. In contrast, unity supports this very well. To better support virtual and augmented reality, the generator should be capable of generating Unity as additional output format. We will try to provide you with a HTC Vice so you can test your implementation adequate. Further, it should be possibe to navigate within the VR model and interact with it. Finding suitable interaction and navigation concepts is a highly creative challenge where you can bring in your own ideas!

* **Expected results**
  * Every currently supported visualization metaphor can be generated in Unity
  * Implementation of a basic interaction and navigation concept using HTC Vive controlers

* **Involved Technologies**  
Java, Xtend, Xtext, Unity, HTC Vive  
* **Knowledge Prerequisite**  
Experience with at least one high-level language, e.g. Java or C++. Experience with Unity is desirable, but not necessary.  
* **Mentor**  
 David Baum [david.baum(at)uni-leipzig.de]

### A-Frame Output
* **Brief explanation**  
 Currently, 2D and 3D visualizations are generated in x3d and x3dom. Unfortunately they don't support HTC Vive. In contrast, Mozillas A-Frame supports this very well. To better support virtual and augmented reality, the generator should be capable of generating Unity as additional output format. We will try to provide you with a HTC Vice so you can test your implementation adequate. Further, it should be possibe to navigate within the VR model and interact with it. Finding suitable interaction and navigation concepts is a highly creative challenge where you can bring in your own ideas!

* **Expected results**
  * Every currently supported visualization metaphor can be generated in A-Frame
  * Implementation of a basic interaction and navigation concept using HTC Vive controlers

* **Involved Technologies**  
Java, Xtend, Xtext, A-Frame, HTC Vive  
* **Knowledge Prerequisite**  
Experience with at least one high-level language, e.g. Java or C++. Experience with A-Frame is not necessary.  
* **Mentor**  
 David Baum [david.baum(at)uni-leipzig.de]

### Visualization metaphors
* **Brief explanation**  
 Currently, ...

* **Expected results**  
  * ...

* **Involved Technologies**  
Java, Xtend, Xtext, x3d, x3dom
* **Knowledge Prerequisite**  
Experience with at least one high-level language, e.g. Java or C++. Experience with x3d/x3dom is not necessary.  
* **Mentor**  
 David Baum [david.baum(at)uni-leipzig.de]

## User Interface



### Multiple Visualization at the same UI
* **Brief explanation**  
So far, only a single view of one model is visualized at the same time. However, for many purposes it is necessary to simultaneously analyse more than one view of the model or to analyse multiple views of different models, e.g. comparing two versions of the same system.

* **Expected results**  
The main result of this idea is, that the UI can handle multiple views of the same model or different models.
As a secund result it should be possible to couple this views, so an user event in one view has also an effekt at the other view. For example the selection of an element in the first view selects also the element at the second view, if it exists and if it's displayed.

* **Involved Technologies**  
JavaScript, x3dom
* **Knowledge Prerequisite**  
Experience with JavaScript. Experience with x3d/x3dom is not necessary.  
* **Mentor**  
 Pascal Kovacs [pkovacs(at)uni-leipzig.de]


## Ruby Extractor

## JQAssistant