# Simple Chart 

A simple online application to create charts.

![simple mock](./pic/simple.png)

This application would allow any user to enter their data, choose a chart to display and get results.

This results can be:
  - Browsed on simple chart web.
  - Accessed from third partie web sites (vía link to image).
  - Exported as PDF, PNG.

# Basic User Stories

Basic epic user stories:
  - As a user I want to pick a given chart type.
  - As a user I want to choose my X and Y axis (or whatever the info requests the chart).
  - As a user I want add my data using an online grid editor like.
  - As a user I want to export the resulting chart in an image or pdf.
  - As a user I want to get a hot link with the resulting chart.
  - As a user I wanto to create and account and keep track of my charts and progress.
  - As a third partie developer I want to generate a pluggable chart type.
  - As a third partie developer I want to have serveral environment where to drop my 
    chart, depending on e.g. d3 or graphic library version.

# Challenges

We have detected the following changes so far:
  - Chart types can be quite heterogeneous, including,
    data structure needed.
  - Chart libraries are evolving, right now we can be 
    using v3 of a given library, later on v4 or whatever...
  - We have to offer a pluggable way of inserting new
    charts, letting developers work on their "thing"
    without having dependencies on the main core repository.

# Proposed mitigiations

Build a solution that
  - Will keep a core application but separate chart viewers (solves versioning problem).
  - Define a set of metadata that will define available
  source for charts, so developers can have clear which
  kind of chart types the can build (this set of metadata
  can grow in the future incorporating new sets and
  extending the core application).

# Architecture

Build separate modules:
  - **App / Dashboard**: entry point will import all the libraries and pluggable charts and let the user choose
  which chart to create.
  - **Viewer(s)**: we will create external libraries that will
  display charts, based on given library version, by doing
  this we won't tie up to a given chart library or version. To get started we will just choose a given chart library and version.
  - **Inline Editor**: Grid like editor, this inline editor we will show side by side with the viewer (that's why we have separated it into a library).
  - **Pluggable charts**: Any third party developer can create their own repo and define a chart (following the metadata and instructions guide), then he can submit it to the simplechart organization for evaluation (integration will be manual, core app will evaluate it and release a new version of the core including that chart, later on we can think about a more elaborated method).

![simple mock](./pic/arch.png)


# Spikes

We need to get started with a real low barrier (providing short but solid steps), spikes proposal:

- Agree on chart library and version: D3js? Version 4? 
- Charting and Metadata definition (manifest):
  - Create a simple bar chart on a separate dummy application, check what data is needed, which kind of inputs.
  - Create simple pie chart on a separate dummy application, check what data is needed which kind of inputs.
  - Create a simple map chart on a separate dummy application, check what data is needed which kind of inputs.  
- Inline edition:
  - Choose the right library for this edition, React-Virtualzied? What other options do we have? 
  - Start by creating a simple grid with fixed entries where a given user can enter data.
  - Provide ideas about what could be do to provide something generic.

The idea once we have this simple spikes is to start discussing about the data structures that we would need to work on the project, and check if the initial architecture proposal makes sense.
