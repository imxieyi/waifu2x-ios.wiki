# TL;DR
Have a try using [waifu2x-caffe](https://github.com/lltcggie/waifu2x-caffe/releases).

# Introduction
## SRCNN
The original waifu2x model, fast and produces great result.

In this App both Core ML and MPSCNN are available. Although Core ML is significantly faster on newer devices (A12+), it is highly recommended that you use MPSCNN since the result is much more consistent.

Source code for Core ML version is in this repository. For MPSCNN version please navigate to [CoreML-MPS](https://github.com/imxieyi/CoreML-MPS).

## CUnet
Produces slightly better details than SRCNN. Consumes significantly more time and memory.

In this App only MPSCNN is available.

# You may ask...
**Why does CUnet require purchase?**

I originally developed this App as a tech demo back in 2017. I never expected it to be as popular as it is now. This is also the reason why I kept it free to download and free of ADs.

However, almost 3 years has passed (as of mid-2020). The amount of time and energy I put into this App has been far beyond a tech demo. Unlike authors of academic papers, I'm not receiving sponsorship from any person/entity. As a pure-personal project I cannot even use any corp resource to develop this (check my profile if you are interested in who I'm working for).

You may also ask: but you are receiving tips from some users?

Guess what? Only 0.13% users has ever tipped and the average amount is $1.5 before Apple taking away 31% of them. It is just negligible. Although I'm not short of money and I don't expect making profit out of the App, some sort of revenues is important to keep me continuing working on this project in the future.

SRCNN will always be free. But if you feel like using a slightly better model, please consider purchasing additional models. This is a one-time purchase and will be available on all your iOS devices.

**Where are the additional models hosted?**

On Apple's server ([link](https://help.apple.com/app-store-connect/#/dev1f52cd4dd?sub=dev456315af2)). It should be available as long as Apple is not in bankruptcy :)

**Will CUnet be open-sourced?**

No. I made [CoreML-MPS](https://github.com/imxieyi/CoreML-MPS) into an "abstract MPSCNN model runner" to support both SRCNN and CUnet with the same engine. So that most of code are exactly the same. The only difference is the creation of ML graph. I don't think it is worth opening the source of how to build CUnet graph on MPSCNN.

**How did you convert the models?**

Core ML is missing some features used in CUnet model. So that you just cannot convert the original caffe model directly to Core ML. Another issue is that both Core ML and MPSCNN uses 32-bit RGBA between layers. For SRCNN it is fine. But CUnet contains too many layers. The cumulated error is terrible and generates the result totally unusable. What I did is just exporting weights from caffe model and build the graph in MPSCNN by hand (very tedious). In this way I can make sure the model is running at the highest precision possible.

**Will there be more models in the future?**

I have plan to do so. But cannot promise on anything.