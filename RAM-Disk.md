# RAM Disk

(use of a RAM Disk is _**experimental**_)

As of Imagr 1.4, you can now utilize a RAM Disk with the following workflows:

- startosinstall
- image

# What do I gain from using a RAM Disk?
Both `asr` (the binary used for restoring an image) and `startosinstall` are designed to work from a **local network**. If you want to host your imagr workflows on GCP (Google Cloud Platform), Amazon (S3/CloudFront) or Akamai, you will be unable to image a machine with any accuracy or reasonable time.

When using the RAM disk option, Imagr calculates the size of your image, creates an appropriately sized RAM disk and then uses `gurl` to download a copy of your image into the RAM disk. If Imagr has a loss in network activity, it will attempt to resume the download or re-download the image (up to three times). Once it has successfully downloaded the image, it will then utilize either `asr` or `startosinstall` to finish the installation process.

## What if I don't have a need for externally hosted workflows?
In testing, a RAM disk can still offer a 20-25% reduction in installation time when using internally/locally hosted workflows.

Example: 10.12.6 AutoDMG
- ASR: 2:25 (2 minutes, 25 seconds)
- RAM Disk + ASR: 1:44 (1 minute, 44 seconds)

This reduction in time is mainly due to the fact that gurl is more performant than asr.

# Minimum Hardware Requirements
While Imagr will dynamically calculate the RAM disk size needed for your installation media, there are minimum requirements for these workflows.

## startosinstall
- Virtual Machine / Physical Machine with 8GB of RAM or higher

## image
- Virtual Machine / Physical Machine with 16 GB of RAM or higher.

A future update may be able to reduce the minimum hardware requirements for an image workflow, but during initial testing, 8GB machines would lock up and/or crash Imagr due to running out of RAM.

## Do I have to have two workflows, depending on hardware requirements?
No. Imagr will calculate the amount of RAM available on the machine and if it does not meet the necessary hardware requirements, it will "downgrade" to the normal installation process for that workflow type.

# Clever tricks with munki and startosinstall and RAM Disk
If your munki server is available online and you are already hosting a 10.13+ dmg for upgrades, you can simply point your workflow to this same url.