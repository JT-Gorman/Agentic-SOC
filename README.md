# Agentic-SOC
This repo will document my first security home lab project. I will put the steps as well as the notes I take along the way in this repo

## Project Outline

This this is my first ever agentic SOC, I created the project outline using Claude. I did not want to use a YouTube video as my main source as I feel that would not be the best outcome for my learning and would more so feel like a tutorial. Instead, I used Claude to create a project outline for someone with no lab, no VMs, and no tools installed.

## Project Goal
The goal of this project is to deliver a system that will detect an attack, open a case, have an AI agent investigate, then wait for human approval before acting. 

## Project Outline
The project will be broken down into 8 phases

### Phase 0: Plan and Setup
1. Create a Github repo with folders for docs, diagrams, rules, workflows, prompts, and evals
2. Write a README that states the goal in three sentences or less
3. Draw a first disagram of the flow: endpoint => SIEM => automation => case => AI agent => human approval
4. Set monthly spending limit for hardware and API use

 ### Phase 1: Get hardware and a hypervisor
1.  Get one computer with virtualization support. Aim for 32 GB of RAM and 500 GB of SSD. With 16 GB, run fewer VMs at once and use a cloud AI model.
2.  Install Proxmox VE on it.
3.  Create an isolated virtual network for the lab, with a firewall VM such as OPNsense controlling internet access.
Done when: a test VM reaches the internet but not your home devices.
Publish: your hardware list, cost and network diagram.
