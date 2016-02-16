# Contributor's Guide

This guide is dedicated to anyone willing to contribute to qWAT. From sending a data sample to giving advices on features, or contributing to documentation, you will find useful informations here.

If you want to go further, you can look at the [[Developer's Guide|Developers_guide]]

## Prerequisites

You will need a GitHub account. Please create one here : https://github.com/join

## Discussing features

TBD

## Data model changes

I need a change in the data model, what is the process ?
- be sure that the required feature is really a change in the data model itself and not the application
- open an issue on GitHub in the data model project ( https://github.com/qwat/qwat-data-model/issues )
- include in your issues a clear and concise explanation of the reasons for the change
- allow some time for others to reply
- participate in the discussion
- do not hesitate to mention concerned people ( like @vpicavet for example ) to notify them of the discussion
- when the discussion converges, a decision is taken by commiters to go for this modification or not
- Denis Rouzaud is the data model release manager and will have final word in case of unclear trend

My change demand has been considered valid. What is next ?
- Two cases : you can write the change, or you want somedy else to do it.

I can write the patch myself, what do I do ?
- Write the patch
- send a pull request to the qwat-data-model repository
- commiters will review and merge it

I want someone to write the modifications, what is the process ?
- a specification is written as new comment to the issue ( by you or someone else)
- impacts on other parts of qWAT are studied, and corresponding issues are opened ( on qwat/QWAT project namely)
- a required funding estimation is done
- funding is found
- development takes place
- a PR is created on the qwat-data-model repository
- commiters will review and merge it

I want to add some custom fields/table to the model, how do I do ?
- See the [[Developer's Guide|Developers_guide]]