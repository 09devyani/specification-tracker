# Specification Tracker

A configurable, stage-based tracker for SAP S/4HANA specification documents, where
**nothing is hard-coded**.

> **Note:** Built at Bristlecone for client US Agribusiness. The code and tracker data belong to
> the company and the client, so this repository describes the project only.

---

## 📌 Overview

Specification documents move through several team stages, and their status is tracked in
a large Excel sheet. Every project needs different columns,
stages and dropdowns.

In this tracker, no column, stage, dropdown or tree level is written in code. All of it
comes from **one Excel config file**, and can also be changed inside the app.

## ✨ Features

| Feature | Details |
|---|---|
| **Tree view** | Group rows by any number of levels; expand, collapse, or keep one group open at a time |
| **Hide and show columns** | Hide a column or a whole stage; a marker stays where it was, and one click shows it again |
| **Column groups** | Works like Excel's grouping: collapse a group to one narrow column and open it again |
| **Stages** | Add, copy, rename, reorder and colour stages, and add fields to them |
| **Master data** | Dropdown lists with colours, including cascading lists (SBU › Division › Sub Division) |
| **Dashboard** | Progress %, status by stage, where items are now, late stages and workload per person |
| **Excel import / export** | Import the tracker or only the dropdown lists; export keeps the column groups |

## ⚙️ Config File

One Excel workbook holds all configuration for a project:

| Sheet | What it holds |
|---|---|
| **Config** | Columns (sort, hide, type, dropdown list, group), sections and column groups |
| **Dropdown data** | All dropdown lists, including the cascading SBU › Division › Sub Division list |
| **Tree View** | Which columns build the tree, top level first |

## 🛠️ Tech Stack

Python · Flask · OpenPyXL · pywin32 · JavaScript · HTML/CSS


