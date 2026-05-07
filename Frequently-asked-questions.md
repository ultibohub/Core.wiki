### Frequently asked questions
------------------------------------------------------------------------

### General
<details><summary><b>What is Ultibo?</b></summary>Ultibo core is an embedded or bare metal development environment for Raspberry Pi. It is not an operating system but provides many of the same services as an OS, things like memory management, networking, filesystems and threading plus much more. So you don’t have to start from scratch just to create your ideas.</details>
<br/>
<details><summary><b>What can Ultibo be used for?</b></summary>
Pretty much anything, you can use Ultibo for making projects, for learning and experimenting or even for teaching. All you need is a bit of imagination to come up with endless possible uses.</details>
<br/>
<details><summary><b>How much does it cost?</b></summary>Ultibo core is free and open source software. You can use it without cost, you can modify it and you can share it with others.</details>
<br/>
<details><summary><b>Is Ultibo based on Linux?</b></summary>
No, Ultibo core is a complete embedded development environment written specifically for creating applications with small single board computers. It uses many concepts from general operating system design and even borrows information from Linux, but Ultibo is not based on anything else.</details>
<br/>
<details><summary><b>Can I install my favorite apps in Ultibo?</b></summary>Not really, Ultibo is not a general purpose operating system. You could port your favorite apps to run under Ultibo but you cannot download an existing app and just run it.</details>
<br/>
<details><summary><b>Why would I use Ultibo instead of Linux or Windows IoT?</b></summary>That’s up to you but sometimes it makes sense for a particular project to not have the extra overhead of a full operating system. Just as both Linux and Windows have their place, so does Ultibo.</details>
<br/>
<details><summary><b>Can I contribute to Ultibo?</b></summary>
Yes, there are many possible ways to contribute, share your projects so that others can learn from them, write code to support a missing feature and submit it or just answer questions in the [[forums|https://ultibo.org/forum/index.php]]. Anything you do will help make Ultibo what you want it to be.</details>
<br/>
<details><summary><b>Why Raspberry Pi, why not (name of other board)?</b></summary>Raspberry Pi is clearly the market leader when it comes to small single board computers for hobby and educational use. We fully intend for Ultibo to support other boards, which ones and when depends on what the community shows interest in.</details>
<br/>
<details><summary><b>How do I request a new feature?</b></summary>
You can post new feature requests in the [[forum|https://ultibo.org/forum/index.php]], there’s no guarantee when the feature will be added but it will go on the list.</details>
<br/>
<details><summary><b>I think I found a bug, where should I report it?</b></summary>All bug reports should be posted in the [[forum|https://ultibo.org/forum/index.php]]. Be sure to include as much detail as you can and, if possible, a simple example that shows the bug.</details><br/>

***

### Make

<details><summary><b>When will Ultibo support (specific hardware or feature)?</b></summary>At present there is no exact roadmap for when features will be added or specific hardware will be supported. Development up to now has focused on making the core feature set both functional and reliable, as we move beyond this phase we will be guided by input from the community to help us set the priority for future development.</details>
<br/>
<details><summary><b>Does Ultibo support all of the Raspberry Pi models?</b></summary>Yes, all Raspberry Pi models are supported including the A, B, A+, B+ and Zero as well as the Raspberry Pi 2B, 3B, 3A+, 3B+, 4B and 400.
The Raspberry Pi Pico isn’t supported because it is a microcontroller not a microprocessor so it doesn’t have enough processing power to support what Ultibo does.</details>
<br/>
<details><summary><b>Can Ultibo access my USB devices like flash drives, keyboards and mice?</b></summary>Yes, Ultibo recognises many standard USB devices such as hubs, flash drives, hard drives, keyboards, mice and CD/DVD drives. This list will grow over time to include other common devices as well.</details>
<br/>
<details><summary><b>Does Ultibo support networks and the internet?</b></summary>Yes, in the 21st century it would seem pointless to make anything that does not have internet connectivity. Ultibo has a full range of network support including a complete winsock2 API, so many examples available online will translate without much effort at all.
</details>
<br/>
<details><summary><b>Is Ultibo able to use multiple CPUs?</b></summary>
Yes, Ultibo uses all 4 CPUs when running on a Raspberry Pi 2, 3 or 4 and distributes threads equally between them. As with most things in Ultibo you can also control precisely which threads run where if you need to.</details>
<br/>
<details><summary><b>Can Ultibo be used for IoT (Internet of Things)?</b></summary>Yes, since IoT is really just another term for embedded devices. The lightweight, self contained and easy to update nature of Ultibo core makes it ideal for making IoT devices.</details>
<br/>
<details><summary><b>Can Ultibo access files on my USB drives and SD cards?</b></summary>Yes, Ultibo includes full support for FAT, NTFS and CDFS so it can access files on most standard USB devices.
</details>
<br/>
<details><summary><b>Can I use an emulator (like QEMU etc) for testing apps I develop with Ultibo?</b></summary>Yes, in fact the Ultibo installer for Windows includes a cut down version of QEMU so you can compile your project and launch it directly in QEMU.</details>
<br/>
<details><summary><b>What if I need more detailed technical information?</b></summary>The best source of detailed information on Ultibo will always be the [[wiki|https://github.com/ultibohub/Core/wiki]]. We’re continually adding more information and if there is something you would like added let us know.</details>
<br/>
<details><summary><b>Is Ultibo ready for creating real products?</b></summary>Yes, we think it is. There are still some missing pieces but Ultibo is already very stable and has more features than many other projects.</details><br/>

***

### Licensing

<details><summary><b>What license does Ultibo use?</b></summary>
The GNU LGPL version 2.1, the same license used by many other popular open source products.</details>
<br/>
<details><summary><b>Can I use Ultibo in a product I sell?</b></summary>Yes, as long as you follow the rules of the GNU LGPL license you can use Ultibo for anything you want.</details>
<br/>
<details><summary><b>Do I have to open my source code if I use Ultibo?</b></summary>No, the GNU LGPL license includes an exemption allowing you to use Ultibo with any source code, even closed source.
</details>
<br/>
<details><summary><b>Can I modify the Ultibo source code to use in my product?</b></summary>Yes, but you must release those modifications (and only those modifications) under the original GNU LGPL license.
</details><br/>

***

### Getting started

<details><summary><b>How do I download Ultibo?</b></summary>
Simply go to the [[download|https://ultibo.org/download/]] page and click on the Ultibo core installer download. This will give you the complete package including the compiler and IDE so you can get started immediately.</details>
<br/>
<details><summary><b>How do I install an Ultibo image on my Raspberry Pi?</b></summary>An Ultibo image only needs to be copied to the SD card to be ready for use. You will also need to copy the Raspberry Pi firmware files onto the card, a link to those can be found on the [[download|https://ultibo.org/download/]] page.</details>
<br/>
<details><summary><b>Do I need anything else to get started?</b></summary>You’ll need a Raspberry Pi of course and an SD card, other than that everything you need to start creating apps is included in the download.</details>
<br/>
<details><summary><b>Do you have example projects I can start with?</b></summary>Yes, from within the Lazarus IDE select Tools, Example Projects from the menu. There are a selection of examples ranging from basic to advanced to help you get started.</details>
<br/>
<details><summary><b>How do I get support?</b></summary>
The best way to get support is to post a question in the [[forums|https://ultibo.org/forum/index.php]]. Make sure you search previous posts and check the [[wiki|https://github.com/ultibohub/Core/wiki]] to see if your question is already answered.</details>
<br/>
<details><summary><b>Where do I buy a Raspberry Pi etc?</b></summary>
There are many great suppliers of Raspberry Pi and accessories all over the world. Take a look at the [[Make|https://ultibo.org/make/]] page for a few suggestions.</details><br/>

***

### Programming

<details><summary><b>What programming language does Ultibo use?</b></summary>Ultibo is written entirely in Free Pascal and is designed to act as a unikernel or a kernel in a run time library. That means when you compile your application the necessary parts of Ultibo are automatically included by the compiler so that your program runs without needing an operating system.</details>
<br/>
<details><summary><b>Why not use a language like C, Python or PHP?</b></summary>There are probably more programming languages available today than you could list on a single page, we decided on Free Pascal because it is powerful, flexible and offers the range of features needed to create Ultibo. If you’ve never tried Pascal give it a go, you might be surprised.</details>
<br/>
<details><summary><b>I am new to Free Pascal, how do I start learning?</b></summary>There are many great resources for Free Pascal programming. Have a look at the list of resources on the [[Make|https://ultibo.org/make/]] page and also check the resources section in the [[wiki|https://github.com/ultibohub/Core/wiki]].</details>
<br/>
<details><summary><b>I already have Free Pascal and Lazarus installed, can I just download the source code?</b></summary>No, Ultibo requires a customised build of both Free Pascal and Lazarus, however you can install our build of Lazarus without affecting your existing installation because the paths have been changed to avoid any conflict.</details>
<br/>
<details><summary><b>Do I need to be an experienced embedded programmer to use Ultibo?</b></summary>No, Ultibo allows you to get started with minimal knowledge of embedded development by providing most of the standard features ready to use. You don’t need to study obscure compiler options or wrestle with linker scripts just to create a working application.</details>
<br/>
<details><summary><b>Can I make graphical applications using forms and buttons etc?</b></summary>No, not yet anyway. Even though the Lazarus IDE is designed for making graphical applications for Windows and Linux, Ultibo doesn’t currently have a windowing interface. You have access to a full 32bits per pixel frame buffer so graphics is totally possible but right now you have to do it the hard way.</details>
<br/>
<details><summary><b>Does Ultibo support multiple languages?</b></summary>Both Lazarus and Free Pascal have been translated into multiple languages and have excellent language support. Ultibo itself has basic unicode support built in and will continue to be enhanced over coming releases.</details><br/>

***

### About

<details><summary><b>How do I pronounce Ultibo?</b></summary>
Sort of like Old T Bone but without the ne !</details>
<br/>
<details><summary><b>What does Ultibo mean?</b></summary>
Nothing really, the Ultibo project originally began as a search for the ultimate box but has become more about making the kinds of things we want to buy, but are not available.</details>
<br/>
<details><summary><b>Who created Ultibo?</b></summary>
Ultibo was created by [[SoftOz|http://softoz.com.au/]], an Australian software development company who believe that the future of technology lies in the incredible possibilities of embedded devices or IoT. Almost all of the code so far was written by SoftOz director and Ultibo co-creator Garry Wood.</details>
<br/>
<details><summary><b>How is Ultibo funded?</b></summary>
Up to the point of release Ultibo was funded personally by its co-creators Garry and Annette, we are now inviting others to help [[sponsor|https://ultibo.org/supporting-ultibo/]] the continued development of what we hope will be an important element in the future of embedded devices.</details>
<br/>
<details><summary><b>How can I support Ultibo?</b></summary>
Like any open source project there are many ways you can help and contribute, becoming a member, writing code, sharing your knowledge or sponsoring a feature just to name a few. We’ve created a [[page|https://ultibo.org/supporting-ultibo/]] to offer some more suggestions.
</details>
<br/>
<details><summary><b>Can I get commercial support for Ultibo?</b></summary>Yes, we can offer a range of support services to suit your needs, please <a href="mailto:info@ultibo.org">contact us</a> to find out more.
</details>
<br/>
<details><summary><b>How can our organization support the Ultibo project?</b></summary>Corporate support such as sponsorship, advertising or other arrangements is always welcome. Please <a href="mailto:info@ultibo.org">contact us</a> to discuss what could suit your needs.
</details><br/>
