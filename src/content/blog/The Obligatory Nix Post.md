---
type: astrolabe
title: "Atelier-Iris: The Obligatory Nix Post"
description: I'd like to be a Nix Purist. Here's why I'm not, and why I wish I was, and why I don't think everyone should be.
publish:
slug: atelier-iris-the-obligatory-nix-post
tags:
draft: true
topics:
  - Atelier-Iris
  - Opinion
  - Nix
---
## Nix, An Introduction  
Nix is a few things. It's a **package manager**, **OS**, and a **programming language**. In this post, I'll mostly be talking about the package manager and OS. First, I'll give an introduction to both.

### Nix, the Package Manager
Nix was first and foremost a package manager. The goal was to build something that would allow you to make configurations that are reproducible and declarative. It achieves this by using a single configuration file (with imports available) and deterministically builds a system configuration based on that. 
// define purist here as a footnote.
## My Experience with Nix, the OS  
// talks about what brought me in in the first place, and why I'm still using NixOS  
## Home-Manager  
// talks about home-manager briefly  
## Nix, The Build System  
// talks about my projects like Horologium, and why I truly love the fact I can just write a flake and import it in my own nixOS system  
## Devshells  
// talks about devshells and theoretically fully pinned developer environments  
## Developer Dependencies on Nix, and Where I fall short  
// talks about npm and python dependencies and why it's been hell, especially for python (and why I ended up using virtual environments for it)  
// talks about how the previous part is against the background of me still wanting the dependencies fully pinned, and although python and node have their own solutions, some part of me still wishes I could declaratively declare it in Nix and simply nix develop. Nix, I think, is the closest I've ever felt to a single developer-toolchain solution  
## And finally, why I don't think everyone should use Nix.
// Highlight my own circumstances and why I chose nix and stuck with it throughout all the trials of the Nix. Talk about who should and shouldn't use it