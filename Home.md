# Getting started

Welcome to the Midden wiki. The goal of this wiki is to provide information about Midden, its architecture, and guides for its use. At the moment, this is a monumental task and is very much a work in progress. 

If you are looking into using Midden then the best thing to do is to post to [Discussions](https://github.com/CafIncubator/Midden/discussions/53) or to contact Bryan Carlson to start a conversation. Going it alone at this point is not recommended.

But for those who like a little pain, here ya go:

## 1. Ensure that Midden is a good fit

Midden makes some assumptions about how your data are managed. It also requires an individual who has some technical expertise and is familiar with things like git, Github, and command line tools. Before moving on to steps 2 and beyond, it may be a good idea to review what we consider [best practices in data management](https://github.com/CafIncubator/Midden/wiki/Best-practices-in-data-management) and see if your current (or future) data system is compatible. You also may want to review some of the [technical details of Midden](https://github.com/CafIncubator/Midden/wiki/Detailed-overview-of-Midden)

## 2. Setup the Midden web tools

As explain in the [technical overview](https://github.com/CafIncubator/Midden/wiki/Detailed-overview-of-Midden), one component of Midden is a web tool. The web tool consists of an online data catalog and an online metadata editor. As Midden is not a hosted service, the web tools need to be setup/installed for your organization.

But you are in luck! There are a lot of free hosting services out there where you can deploy your very own instance of Midden. So far our users have been successful with Github Pages, Azure Static Web Apps, and a on-prem server.

A guide for installing the web tools using Github Pages can be found [here](https://github.com/CafIncubator/Midden/wiki/Installing-Midden-Github-Pages).