Most of you have some experinece iinstalling software on your laptop/pc (hereafter machine), so most of this shouldn't be new to you. I will however point out some basic things that you need to be aware of when installing software.

## Operating System

Be sure to note your operating system. Most software instalations will automatically detect which OS you are running (Windows or macOS) and point you to the right download. There are other operating systems, some rather important (namely Linux and it's cousins), but I'll assume that if you're running Linux you can install the relevant software in your preffered manner.

It is sometimes important to know which _version_ of operating system you are running so that you can download the correct software. Typically you are regularly updating your machine and you are downloading a regularly updated software product (both Ollama and Knime are) which usually doesn't have any problems. But if you run into unexpected problems, check the version of your OS ([Windows](https://learn.microsoft.com/en-us/windows/client-management/client-tools/windows-version-search) & [macOS](https://support.apple.com/en-us/109033)) and make sure it is compatible with Ollama (Windows 10 or later, macOS 14 Senoma or later).

### Windows

For windows machines, it is particularly important to note if you need the 32 or 64 bit instalation.
[TechSoup](https://www.techsoup.org/support/articles-and-how-tos/do-i-need-the-32bit-or-64bit) has a good article on the differences and how to check, but the official [Windows Documentation](https://support.microsoft.com/en-us/windows/32-bit-and-64-bit-windows-frequently-asked-questions-c6ca9541-8dce-4d48-0415-94a3faa2e13d) is usually my go to reference.

### MacOS

Mac's don't really need to worry about the 32 vs 64 bit processors, they only sell 64 bit nowadays. But they did make a recent change in the way they make their chips that significantly changes the way it processes (for better or worse). If you have a newer M1 (M2, M3, etc...) chip, that's important for some software instalations. [You can easily check](https://tecadmin.net/apple-silicon-vs-intel-identify-mac-processor/) by going to the apple in the top left > About This Mac > Chip.

## Hardware requirements eg. Disk space and Ram

It might also be important, especially with Ollama, to note how much free space you have on your machine as well as how much RAM you have. If you try to install the software (or more likely the actual model) and run out of space, the installation will fail and you will need to make more room before you can install. We need at least `5 GB` in order to use a useful model, but `20 GB` is preferred.

If you do not have a machine readily available that can meet the requirements necessary to complete this assignment (I realize there may be quite a few of you as this is an intensive assignment) reach out to me and we will make certain arrangements.

# Install Ollama
In this section we'll be downloading Ollama to be able to run LLM machines locally on your laptop for free.
By the end of this tutorial you will:
- Install **Ollama**, a tool for running large language models (LLMs) locally on your laptop for free.
- Verify that the installation works by running a basic test command.
- Reflect briefly on your experience setting up a local LLM
should have installed Ollama and been able to get it running.

## **Part 1: Installation**

1. Go to the [Ollama website](https://ollama.com/download) and download the installer for your operating system (Mac, Windows, or Linux).
2. Follow the on-screen instructions to complete the installation.
3. Open a terminal (Command Prompt, PowerShell, or Terminal app, depending on your OS).
4. Run the following command to confirm Ollama is installed correctly:
	 `ollama --version`
Alternatively you could visit http://localhost:11434/ in your favorite browser. You should see something like `Ollama is running`
<img width="791" height="151" alt="image" src="https://github.com/user-attachments/assets/d1bd9347-0fd1-4d3a-ac81-b47fd8ff39a7" />

If you have any questions about installing, the first 2 minutes of [this video](https://www.youtube.com/watch?v=VBFndrvxpCI) does a pretty good job of walking you trhough it.

## Part 2: Running Your First Model
1. Pull and run the `llama3:instruct` model with the following command
	`ollama run llama3:instruct`
	If you prefer a different model, there are [many to choose from](https://ollama.com/search). Feel free to try something else out, like `LLaMa 2` with `ollama run llama2` 
3. Wait a few minutes for the LLM model to download (varies depending on internet connection)
4. When prompted, try it out! Hopefully, you will see a message like `>>> Send a message (/? for help)`, just type a message to your new LLM friend.
5. Finish the session by typing `/bye`



## Part 3: Access it via API

There are two methods to verify you can access ollama via api, either Postman or through your Broswer.
I recommend using postman because it is easier to understand and more powerful. If you are familiar already with apis and their usage, you can use the curl command to try it out.

### Using Postman
1. Open Postman (either the [app](https://www.postman.com/downloads/) or [website](https://www.postman.com/) 
2. Create a new http request
3. Set the request type to `POST`
4. In the URL field, enter: `http://localhost:11434/api/generate`
5. Select the body tab
6. Choose raw and set format to `JSON`
7. Copy the following JSON:
``` json
{
	  "model": "llama3:instruct", //any models pulled from Ollama can be replaced here
	  "prompt": "Write a haiku about computers.", //The prompt should be written here
          "stream": false
}
   ```
8. Click Send!
<img width="1392" height="912" alt="image" src="https://github.com/user-attachments/assets/cee0b2c6-9390-4058-9021-6be1fa300cce" />


### Using Your Browser
See [notes page](./Notes.md)

Visit https://ollama.com/download and install Ollama.

If you have any questions about installing, the first 2 minutes of [this video](https://www.youtube.com/watch?v=VBFndrvxpCI) does a pretty good job of walking you trhough it.

Check ollama is installed an running by visiting http://localhost:11434/ in your favorite browser. You should see something like `Ollama is running`
<img width="791" height="151" alt="image" src="https://github.com/user-attachments/assets/d1bd9347-0fd1-4d3a-ac81-b47fd8ff39a7" />

If you see that ollama is running, try pulling a model down to play with.
You'll need internet to do that, as well as some patience. It may take a while to 'pull the manifest'.

Open a command line interface (like powershell, or terminal) and run the command `ollama run llama3:instruct`
Again, the [same video as above](https://www.youtube.com/watch?v=VBFndrvxpCI&t=93s) will walk you through this in windows if you need some guidance.

Hopefully, after the download is complete, you will see a message like `>>> Send a message (/? for help)`
Go ahead and type something as if you were chatting with someone.
Congrats! You just used an LLM on you local computer! 

