# Intro

Welcome to Flare System's ideas list for Google Summer of Code 2020.

Flare Systems helps their customers monitor their digital footprint to reduce digital risk and fraud. We enable financial institutions to continuously monitor threats caused by human error and malicious actors to protect their data, financial resources, and reputation.

Flare Systems's core technology stack is built on open source software. Contributing back to these projects is an essential part of the company's values.

For this year's Google Summer of Code, we have identified two projects for which we will be accepting proposals.


# python-purple

[libpurple](https://developer.pidgin.im/wiki/WhatIsLibpurple) is a library used for developing IM programs. The community has written libpurple plugins to support various IM protocols such as IRC or Jabber. These plugins can then be used by all programs that use libpurple, allowing for sharing code easily between programs.

There used to be a project to create python bindings for libpurple, allowing python users to quickly create IM programs that can interact with multiple chat protocols. However, the project was never brought to a usable state and all activity ceased in 2011.

In 2019, Flare Systems has brought the project back to life at [flared/python-purple](https://github.com/flared/python-purple). Since then, most of the codebase has been rewritten and the following changes were made:
 - improved and simplified the API
 - ported to python3
 - created tests 
 - mypy support

## Ideas

There are a lot of exciting things to do with python-purple, and we would love to receive original ideas. Please use this list as a guideline and feel free to suggest related ideas.


### libpurple plugins in python

python-purple allows for using libpurple in python programs. However, libpurple plugins for supporting new chat protocols must still be written in C. It would be interesting to explore methods that would allow for writing libpurple plugins in Python.

### support for libpurple 3.x

python-purple is currently built and tested against libpurple 2.x. However, the developement of new plugins and features is most likely going to happen in the developement version of libpurple, 3.x. It would be interesting to begin testing python-purple with libpurple 3.0 and see what works needs to be done to support the new 3.0 features.


# dramatiq

## Improving task-dashboard

Details soon.

## Improving task-logs

Details soon.

# Contact

While all applications need to be submitted trough the Google Summer of code website, it would increase your chance of being selected if you communicated with us in advance to discuss your ideas. This is especially important for original ideas.

Feel free to ask questions and discuss ideas at oss@flare.systems