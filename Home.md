The Emotion Media Center
========================

**EpyMC** is a Media Center application written in python that use the Enlightenemnt Foundation Library as the living base. The software is Open Source and multiplatform, it should work on every platform, as soon as you have installed the EFL and its python bindings. Thus at the moment the target platform is linux as all the delopment and testing is done on it.

![](https://github.com/DaveMDS/epymc/blob/master/doc/ss/emc_01.jpg)

## Features ##

- The core has a **modular structure**, every activity in the media center is a module that can be enabled/disable at runtime.
- An abstract **input event system** make the interface controllable by variuos input device, such as mouse, keybord, infrared remote controller and joystick. More input device can be supported by just writing a simple module for it. The distribution also ships with an experimental web-based controller, so that you can control the media center from your smartphone.
- All the application is written in the **python** language to speedup the development and to make the application highly **portable**, the same codebase will work (without recompile and friends) on every platform where the efl are supported.
- Various **online sources** are used to fetch info for your media.
- Thanks to the use of the EFL the application can run on different graphic backend, usually the super-fast software engine or the OpenGL/ES engine.
- Fully **translatable**, at the moment it comes with English and Italian translation.
- The UI is **fully scalable** and the interface scale can be changed from the config section, this make EpyMC works well with different screen resolutions.

## Todo ##

- Handle remote url (like smb:// and so on)... just by mounting remote stuff?
- Photo Module (low-priority)

