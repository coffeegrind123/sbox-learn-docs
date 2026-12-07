---
title: Git LFS & .gitattributes setup
slug: beswitched/git-lfs
url: https://sbox.game/learn/beswitched/git-lfs
author: BESWITCHED
author_slug: beswitched
topic: Capable
content_type: Text
tags: [git, gitattributes, github, lfs]
rating: 2
views: 768
upvotes: 2
downvotes: 0
updated: 'Updated

  3 months ago'
summary: A guide on how to setup Git Large File Storage (LFS) for S&box
scraped_at: '2026-12-07T16:50:54Z'
---

# Git LFS & .gitattributes setup

> A guide on how to setup Git Large File Storage (LFS) for S&box

# How to set up Git LFS

> *Git Large File Storage (LFS) replaces large files such as audio samples, videos, datasets, and graphics with text pointers inside Git, while storing the file contents on a remote server like GitHub.com or GitHub Enterprise.*[![](https://cdn.sbox.game/upload/b/4d223b23/ed8e/4145/b653/15ac6f409afc.gif)](https://cdn.sbox.game/upload/b/4d223b23/ed8e/4145/b653/15ac6f409afc.gif)

*Source:* [*Git Large File Storage*](https://git-lfs.com)

## 1. Installation

Git LFS is included in the distribution of [Git for Windows](https://gitforwindows.org). 

If not already installed on your system, install it here: [git-lfs.com](https://git-lfs.com)

## 2. Setup

**1. Go to the root directory of your project you want to use Git LFS in, open up the terminal and type:**

```
git lfs installgit lfs install
```

**2. Create a** **`.gitattributes`** **file  
  
3. Paste the following into the newly created file:**

```
# S&Box file types.
*.scene filter=lfs diff=lfs merge=lfs -text
*.vpk filter=lfs diff=lfs merge=lfs -text
*.pak filter=lfs diff=lfs merge=lfs -text
*.map filter=lfs diff=lfs merge=lfs -text
*.resource filter=lfs diff=lfs merge=lfs -text
*.prefab filter=lfs diff=lfs merge=lfs -text

*.vmap filter=lfs diff=lfs merge=lfs -text
*.vmap_lighting filter=lfs diff=lfs merge=lfs -text
*.vmap_nav filter=lfs diff=lfs merge=lfs -text

# Materials / Shaders / VFX
*.vmat filter=lfs diff=lfs merge=lfs -text
*.vfx filter=lfs diff=lfs merge=lfs -text
*.vpcf filter=lfs diff=lfs merge=lfs -text

# 3D Models
*.vmdl filter=lfs diff=lfs merge=lfs -text
*.vmdl_phys filter=lfs diff=lfs merge=lfs -text

*.dmx filter=lfs diff=lfs merge=lfs -text 
*.vox filter=lfs diff=lfs merge=lfs -text 
*.blend filter=lfs diff=lfs merge=lfs -text
*.collada filter=lfs diff=lfs merge=lfs -text
*.dae filter=lfs diff=lfs merge=lfs -text
*.dxf filter=lfs diff=lfs merge=lfs -text
*.fbx filter=lfs diff=lfs merge=lfs -text
*.jas filter=lfs diff=lfs merge=lfs -text
*.obj filter=lfs diff=lfs merge=lfs -text
*.ply filter=lfs diff=lfs merge=lfs -text
*.stl filter=lfs diff=lfs merge=lfs -text
*.glb filter=lfs diff=lfs merge=lfs -text

# Animation
*.vmdl_anim filter=lfs diff=lfs merge=lfs -text
*.anim filter=lfs diff=lfs merge=lfs -text
*.animgraph filter=lfs diff=lfs merge=lfs -text
*.motion filter=lfs diff=lfs merge=lfs -text
*.smd filter=lfs diff=lfs merge=lfs -text

# GPU
*.dds filter=lfs diff=lfs merge=lfs -text
*.ktx filter=lfs diff=lfs merge=lfs -text
*.ktx2 filter=lfs diff=lfs merge=lfs -text
*.basis filter=lfs diff=lfs merge=lfs -text

# Image / Texture
*.bmp filter=lfs diff=lfs merge=lfs -text
*.exr filter=lfs diff=lfs merge=lfs -text
*.gif filter=lfs diff=lfs merge=lfs -text
*.hdr filter=lfs diff=lfs merge=lfs -text
*.iff filter=lfs diff=lfs merge=lfs -text
*.jpeg filter=lfs diff=lfs merge=lfs -text
*.jpg filter=lfs diff=lfs merge=lfs -text
*.pict filter=lfs diff=lfs merge=lfs -text
*.png filter=lfs diff=lfs merge=lfs -text
*.psd filter=lfs diff=lfs merge=lfs -text
*.tga filter=lfs diff=lfs merge=lfs -text
*.tif filter=lfs diff=lfs merge=lfs -text
*.tiff filter=lfs diff=lfs merge=lfs -text
*.vtex filter=lfs diff=lfs merge=lfs -text

# Audio
*.mp3 filter=lfs diff=lfs merge=lfs -text
*.wav filter=lfs diff=lfs merge=lfs -text
*.flac filter=lfs diff=lfs merge=lfs -text
*.aiff filter=lfs diff=lfs merge=lfs -text
*.aac filter=lfs diff=lfs merge=lfs -text
*.vsnd filter=lfs diff=lfs merge=lfs -text

# Video
*.mp4 filter=lfs diff=lfs merge=lfs -text
*.mov filter=lfs diff=lfs merge=lfs -text
*.webm filter=lfs diff=lfs merge=lfs -text

# Multi Media
*.ogg filter=lfs diff=lfs merge=lfs -text# S&Box file types.
*.scene filter=lfs diff=lfs merge=lfs -text
*.vpk filter=lfs diff=lfs merge=lfs -text
*.pak filter=lfs diff=lfs merge=lfs -text
*.map filter=lfs diff=lfs merge=lfs -text
*.resource filter=lfs diff=lfs merge=lfs -text
*.prefab filter=lfs diff=lfs merge=lfs -text

*.vmap filter=lfs diff=lfs merge=lfs -text
*.vmap_lighting filter=lfs diff=lfs merge=lfs -text
*.vmap_nav filter=lfs diff=lfs merge=lfs -text

# Materials / Shaders / VFX
*.vmat filter=lfs diff=lfs merge=lfs -text
*.vfx filter=lfs diff=lfs merge=lfs -text
*.vpcf filter=lfs diff=lfs merge=lfs -text

# 3D Models
*.vmdl filter=lfs diff=lfs merge=lfs -text
*.vmdl_phys filter=lfs diff=lfs merge=lfs -text

*.dmx filter=lfs diff=lfs merge=lfs -text 
*.vox filter=lfs diff=lfs merge=lfs -text 
*.blend filter=lfs diff=lfs merge=lfs -text
*.collada filter=lfs diff=lfs merge=lfs -text
*.dae filter=lfs diff=lfs merge=lfs -text
*.dxf filter=lfs diff=lfs merge=lfs -text
*.fbx filter=lfs diff=lfs merge=lfs -text
*.jas filter=lfs diff=lfs merge=lfs -text
*.obj filter=lfs diff=lfs merge=lfs -text
*.ply filter=lfs diff=lfs merge=lfs -text
*.stl filter=lfs diff=lfs merge=lfs -text
*.glb filter=lfs diff=lfs merge=lfs -text

# Animation
*.vmdl_anim filter=lfs diff=lfs merge=lfs -text
*.anim filter=lfs diff=lfs merge=lfs -text
*.animgraph filter=lfs diff=lfs merge=lfs -text
*.motion filter=lfs diff=lfs merge=lfs -text
*.smd filter=lfs diff=lfs merge=lfs -text

# GPU
*.dds filter=lfs diff=lfs merge=lfs -text
*.ktx filter=lfs diff=lfs merge=lfs -text
*.ktx2 filter=lfs diff=lfs merge=lfs -text
*.basis filter=lfs diff=lfs merge=lfs -text

# Image / Texture
*.bmp filter=lfs diff=lfs merge=lfs -text
*.exr filter=lfs diff=lfs merge=lfs -text
*.gif filter=lfs diff=lfs merge=lfs -text
*.hdr filter=lfs diff=lfs merge=lfs -text
*.iff filter=lfs diff=lfs merge=lfs -text
*.jpeg filter=lfs diff=lfs merge=lfs -text
*.jpg filter=lfs diff=lfs merge=lfs -text
*.pict filter=lfs diff=lfs merge=lfs -text
*.png filter=lfs diff=lfs merge=lfs -text
*.psd filter=lfs diff=lfs merge=lfs -text
*.tga filter=lfs diff=lfs merge=lfs -text
*.tif filter=lfs diff=lfs merge=lfs -text
*.tiff filter=lfs diff=lfs merge=lfs -text
*.vtex filter=lfs diff=lfs merge=lfs -text

# Audio
*.mp3 filter=lfs diff=lfs merge=lfs -text
*.wav filter=lfs diff=lfs merge=lfs -text
*.flac filter=lfs diff=lfs merge=lfs -text
*.aiff filter=lfs diff=lfs merge=lfs -text
*.aac filter=lfs diff=lfs merge=lfs -text
*.vsnd filter=lfs diff=lfs merge=lfs -text

# Video
*.mp4 filter=lfs diff=lfs merge=lfs -text
*.mov filter=lfs diff=lfs merge=lfs -text
*.webm filter=lfs diff=lfs merge=lfs -text

# Multi Media
*.ogg filter=lfs diff=lfs merge=lfs -text
```

*Source:* [*.gitattributes Made Easy By Xolotl*](https://steamcommunity.com/sharedfiles/filedetails/?id=3716094787)

 You can also use the terminal to configure additional files/file extensions at any time:  
`git lfs track "*.psd"`

**5. Ensure the****`.gitattributes`****file is tracked (****`git add .gitattributes`****) and use Git as you normally would.**

Note that defining the file types Git LFS should track will not, by itself, convert any pre-existing files to Git LFS, such as files on other branches or in your prior commit history. To do that, use the [git lfs migrate](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-migrate.adoc?utm_source=gitlfs_site&utm_medium=doc_man_migrate_link&utm_campaign=gitlfs) command.
