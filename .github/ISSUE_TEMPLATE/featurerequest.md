---
name: featureRequest
about: Describe this issue template's purpose here.
title: ''
labels: ''
assignees: ''

---

name: Feature Request
description: Suggest a new feature
title: "[Feature]: "
labels: ["enhancement"]
body:
  - type: input
    id: name
    attributes:
      label: What is your name?
      placeholder: ex. Sertha Taweewattana
    validations:
      required: true
  - type: dropdown
    id: request-type
    attributes:
      label: Type of request?
      options:
        - New Feature
        - Improvement
        - Documentation
      default: 0
    validations:
      required: true
  - type: input
    id: os
    attributes:
      label: What is the OS which you want to suggest?
      placeholder: ex. Windows 11
    validations:
      required: true
  - type: textarea
    id: details
    attributes:
      label: What are the details of your suggestion?
      description: Explain what do you want
      placeholder: Feature details!
    validations:
      required: true
