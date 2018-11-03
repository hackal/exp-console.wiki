# Let’s start
Hi, thank you for contributing or fixing anything in this project. Your work __is appreciated__ ❤

## Terminology
Firstly let’s make sure that you are familiar with the terminology used in this documentation

__Devtools__ - Developer tools for Chrome. The window with DOM structure, Console and of course Exponea console  

__Item or Event__ - parsed Exponean web-api-request command (or commands for bulk)

__Request__ - raw Exponean web-api-request

## Scripts
Chrome extensions have many scripts running at the same time. Here are some that exponea console uses one we use are:

__Background script__ - Running at all time the Chrome is open. The main logic is executed here and distributed over other scripts.

__Devtools script__ - Dependent on a specific tab when Devtools are opened. You could call it our front-end

__Popup script__ - Runs when you click on the extension icon.  

__Content script__ - Script running on the specific tab has access to a page DOM and also a chrome sdk

__Web script__ - This script is injected. And runs directly on a page window (can access js variables). Does not have access to a chrome sdk.

## Logic & flow
For much more in-depth explanation check this [UML graf](https://drive.google.com/open?id=17YdQz8eZR-TYFardrl5PAnvesMxg13d6) open it in __draw.io__

## Installation
With that out of our way let's [install](https://github.com/hackal/exp-console/wiki/Installation) the extension and set up our environment