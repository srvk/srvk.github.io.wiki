This is the Wiki that goes with the Speech Recognition Virtual Kitchen's [Github repository](https://github.com/srvk). If you are looking for ready-to-run VMs (or if this site looks too messy), go to the [main website](http://speech-kitchen.org/). This [repository](https://github.com/srvk) contains the corresponding source code (if available). Typically, we provision with [Vagrant](https://www.vagrantup.com/), but some machines are also (or only) available as [Docker](https://docker.com) containers. You can also find ready-to-run VMs on [AWS](http://aws.amazon.com/).

Documentation is available for [Vagrant](https://github.com/srvk/srvk.github.io/wiki/Vagrant-README), [Docker](https://github.com/srvk/srvk.github.io/wiki/Docker-README), and [AWS](https://github.com/srvk/srvk.github.io/wiki/AWS-AMI-README).

### Available Machines
Using the code in these repositories, you can build a VM (or a container) locally. You can then easily make changes, or build the VM so that it runs optimally on your own cluster or various cloud providers.

* [Prix Fixe](http://speech-kitchen.org/prix-fixe-vm/) (A very basic VM for first time speech recognition learning)
* [ivw (Interaction in Virtual Worlds)](https://github.com/srvk/ivw)
* [ivw3](https://github.com/srvk/IVW-v3) Builds on IVW; dialog system for Harry Potter-like potion making using a stack
* [Mario XFCE](https://github.com/srvk/Mario-XFCE) A very simple demo of launching an XFCE panel in a window, to bring up other X11 windowed applications from within a Vagrant virtual machine.
* [Mario Base Box](https://github.com/Mario-base/Vagrant) This is the Mario Vagrant base box, which is a vanilla Ubuntu 14.04 install configured with audio and X11 forwarding, and nothing else
* [Kaldi Base Box](https://github.com/Mario-kaldi/Vagrant) Starting with the Mario Vagrant base box, this code installs Kaldi 'from scratch'
[//]: # (* [Arabic Transcriber](https://github.com/srvk/Arabic-transcriber/Vagrant))
[//]: # ([WIKI](https://github.com/srvk/WELCOME/wiki/ArabicTranscriber))
* [tedlium](https://github.com/srvk/tedlium) a fully open-source Kaldi training setup which also has a graphical user interface with error analysis for speech developers.
* [eesen-transcriber](https://github.com/srvk/eesen-transcriber) A system to transcribe audio from most audio and video formats - into subtitles and/or raw text. Based on [kaldi-offline-transcriber](https://github.com/alumae/kaldi-offline-transcriber) and [eesen](https://github.com/yajiemiao/eesen)

### Add-On Experiments
Some repositories do not contain code to re-build a VM, but contain "add-on" stuff that you can install into an existing VM in order to install its functionality.

* [Kaldi-LM-Build](https://github.com/srvk/Kaldi-LM-Build) an add-on for Kaldi experiments to build language models from sample text [Kaldi Language Model Building on Speech-Kitchen.org](http://speech-kitchen.org/kaldi-language-model-building/)