---
title: "Extraction form tool"
description: "A browser form for recording extracted data, written with the help of Generative AI."
date: 2026-09-24
date-modified: 2026-09-24
---

This page briefly describes the [html tool](./coding_tool.html){target="_blank" rel="noopener"} I used to support the extraction process.
Elsewhere, there is a summary of the [extraction form](../extraction_form.html), as well as a more detailed explanation on the [main page for this project](../index.html). 

## What it is 
I consulted Claude.ai (a generative AI tool) to help me develop a tool that uses html code to simplify the extraction process. It accepts a .csv file exported from Zotero, locally loads it (no data is sent anywhere), and allows it to be edited and saved. Items (journal articles) are shown one at a time with free-text fields to type in and dropdowns where appropriate. It will update the file every 20 seconds as a kind of autosave feature.

Essentially it is a tool for editing and saving a file that holds the data extracted for the analysis. 

## What it is not
I have used Generative AI to help me develop a tool to store open-ended commentary as I read articles and other publications relevant to the study. I am emphatically not using Generative AI tools to summarise or extract data for me. The purpose of this project is to encourage (in myself) an extended engagement with the literature at the heart of this study. 

## Using it
Export a collection from Zotero as CSV. Open the tool, click **Open CSV...** and select the file. The tool maps Zotero's column names to its own, discards the columns it doesn't need and adds any extraction fields that are missing. 

Nothing is transmitted anywhere. The file is read and written locally through the browser and the page makes no network requests. It is added here 'as is' as part of working towards a transparent process. 

