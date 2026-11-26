# Process

## Timeline

This project will progress through four distinct phases. The preparation phase has started as part of the proposal development. The general scoping phase will then start off the more intensive expert process with a focus on sorting out definitions and identifying best practices, planned to coincide with the PSC’s pre-season planning activities. The bulk of the project timeline is dedicated to the PSC-focused phase, which will coordinate qualitative evaluations of specific digital twin ideas while existing decision-support tools and data flows are in active use during the season. Finally, the synthesis phase will consolidate the discussions and feedback into clear, practical recommendations and identify a shortlist of 2-3 feasible and potentially useful digital twin candidates with detailed technical specifications.

 <img src="https://github.com/SOLV-Code/DigitalTwinFeasibilityForPSC/blob/main/GeneralData/Images/ProjectTimeline.PNG" width="800">


## Participants

### Organizing Team

* **Gottfried Pestal** ([SOLV Consulting](https://www.solv.ca/), ORCID: [0000-0002-2499-8982](https://orcid.org/0000-0002-2499-8982))

* **Scott Akenhead** (ORCID: [0000-0003-1218-3118](https://orcid.org/0000-0003-1218-3118))


### Digital Twins / Dynamic Modelling Experts  

* **Dr. Eduardo Martins** (University of Northern British Columbia, ORCID: [0000-0003-3500-9331](https://orcid.org/0000-0003-3500-9331))

* **Dr. Lene Sortland** (Norwegian Institute for Nature Research, ORCID: [0000-0001-8889-5395](https://orcid.org/0000-0001-8889-5395))


### PSC Family and Other Salmon Decision-Support Experts


* **Dr. Tomas Bird** (Fisheries and Ocean Canada, ORCID: [0000-0003-1345-6480](https://orcid.org/0000-0003-1345-6480))

* **Dr. Jon Chamberlain** (Fisheries and Oceans Canada, Division Manager - Ocean Sciences)

* **Dr. Brendan Connors** (Fisheries and Oceans Canada, ORCID: [0009-0009-7986-6221](https://orcid.org/0009-0009-7986-6221))

* **Dr. Curry Cunningham** (University of Alaska Fairbanks, ORCID: [ ORCID: [0000-0002-1234-1297](https://orcid.org/0000-0002-1234-1297))

* **Kaitlyn Dionne** (Fisheries and Oceans Canada)

* **Dr. Cameron Freshwater** (Fisheries and Oceans Canada, [Profile](https://www.researchgate.net/profile/Cameron-Freshwater))

* **Dylan Glaser** (Fisheries and Oceans Canada, [Profile](https://www.researchgate.net/profile/Dylan-Glaser))

* **Dr. Charles Hannah** (Fisheries and Oceans Canada, ORCID: [0000-0002-0238-5683](https://orcid.org/0000-0002-0238-5683))

* **Dr. Patrick Thompson** (Fisheries and Ocean Canada, ORCID: [0000-0002-5278-9045](https://orcid.org/0000-0002-5278-9045))

* **Dr. Yi Xu** (Washington Department of Fish and Wildlife, [Profile](https://www.researchgate.net/profile/Yi-Xu-49))
   
   
## GitHub tools  
### Issues 
GitHub Issues works inside a GitHub repo to plan, discuss, and track ideas, tasks, feature requests, and bugs.
[about issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/about-issues)  
[short video](https://www.youtube.com/watch?v=6HWw7rhwvtY&t=2)

Key Features  
* **Hierarchy & Relationships:** Break large tasks into sub-issues and track issue dependencies. [Quickstart](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/quickstart)   
* **Metadata & Organization:** Add assignees, labels, issue types, milestones, and custom fields.    
* **Project Boards:** Connect issues to GitHub Projects to view work as boards, tables, or custom charts across repositories.  
[youtube](https://www.youtube.com/watch?v=6HWw7rhwvtY&t=2)   
* **Code & AI Integration:** Link pull requests, branches, or specific lines of code, and delegate tasks to *GitHub Copilot.*  
[github platform](https://github.com/platform)  

Creating an Issue  
1. Go to your repository on GitHub, select Issues tab.
2. Click New issue (or choose an issue template if available).
3. Enter a descriptive title and details, set labels/assignees/milestones, and submit.
[creating an issue](https://docs.github.com/articles/creating-an-issue)   
4. You can also create/manage issues via GitHub CLI, GitHub Desktop, GitHub Mobile, or the REST and GraphQL APIs.
[about issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/about-issues)   

Service Status  
If you are checking for platform disruptions rather than the feature: [GitHub Status](https://www.githubstatus.com/) lists live operational health;  [Downdetector](https://downdetector.ca/status/github/) tracks user-reported outages.  

### Pages   
GitHub Pages turns a GitHub repo into a live, and **public**, website — separate hosting not required. It takes HTML, CSS, and JavaScript files straight from a GitHub repo, (optionally) runs the files through a build process, and publishes a website.
[examples](https://github.com/collections/github-pages-examples).   

Getting started to, step by step: [quickstart](https://docs.github.com/en/pages/quickstart)  

To add/edit new pages, add posts, requires(?) Jekyll. [Instructions](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/adding-content-to-your-github-pages-site-using-jekyll#about-content-in-jekyll-sites)  

### Actions   
GitHub Actions is a continuous integration and continuous delivery (CI/CD) platform. It lets you/us build, test, and deploy _steps_ in _jobs_ in a _workflow_ …  automatically.   

**The idea:** A digital twin is a workflow that routinely and automatically reads a data source (or several) and kicks off subsequent steps: transform, load, simulate, report,.   
Actions lets you automatically run a workflow when an _event_ happens in your repository, including something scheduled: read a river gauge every morning, check for a survey report,. 
This is an accessible and efficient route to experiments with Salmon Digital Twins, albeit nontrivial. 
[Understanding Github Actions](https://docs.github.com/en/actions/get-started/understand-github-actions#next-steps)   

A workflow can proceed as _jobs_ (a suite of steps) across separated computers. A step can be an AI agent with skills: https://github.com/features/actions. Steps and jobs can be in containers (Docker, Kubernetes).
GitHub provides Linux, Windows, and macOS virtual machines to run a workflow, or we can host _runners_ (executable code) elsewhere. 
Hopefully there are IT gunslingers amongst collaborators – speak up! –  to help mere ecologists deal with 2026 technology.

### Interactive Website
The shinylive package lets us host a Shiny app directly on GitHub Pages:
[Rshiny/shinylive](https://hbctraining.github.io/Training-modules/RShiny/lessons/shinylive.html)   
Mentioned because we need to consider _user experience_ from the get-go. 

**How:** Standard GitHub Pages only serve static files, so traditional Shiny apps cannot run there – they need a live R or Python server.
BUT shinylive solves this by compiling your app into WebAssembly (via webR for R or Pyodide for Python), shifting all the computing from a server directly into the visitor's web browser.   
More:   
	[r-shinylive](https://posit-dev.github.io/r-shinylive/)  
 [Wytamma](https://github.com/Wytamma/shiny-github)  
 [Gemini précis:](https://share.google/aimode/lz9ECrIVoS3JYQAUY) 

