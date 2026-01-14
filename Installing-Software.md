Most of you have some experinece installing software on your laptop/pc (hereafter machine), so most of this shouldn't be new to you. I will however point out some basic things that you need to be aware of when installing software.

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
- Access it via an API interface.
- Reflect briefly on your experience setting up a local LLM.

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
1. Pull and run the `llama3:instruct` model with the following command `ollama run llama3:instruct`.
If you prefer a different model, there are [many to choose from](https://ollama.com/search). Feel free to try something else out, like `LLaMa 2` with `ollama run llama2`.
3. Wait a few minutes for the LLM model to download (varies depending on internet connection).
4. When prompted, try it out! Hopefully, you will see a message like `>>> Send a message (/? for help)`, just type a message to your new LLM friend.
5. Finish the session by typing `/bye`. Congrats! You've just used your first local LLM, and you can use it for free all day long!

## Part 3: Access it via API

There are two methods to verify you can access ollama via api, either **Postman** or through **Curl**.
I recommend using postman because it is easier to understand. If you are familiar already with APIs and their usage, you can use the curl command to try it out.

### Using Postman
1. Open Postman (either the [app](https://www.postman.com/downloads/) or [website](https://www.postman.com/)).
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
<img width="967" height="912" alt="image" src="https://github.com/user-attachments/assets/8dea70bf-2794-465a-811a-e6b2de80bac8" />

### Using Curl
Run the Curl version of the above request in your terminal:
``` Curl
curl http://localhost:11434/api/generate -d '{
	  "model": "llama3:instruct",
	  "prompt": "Write a haiku about computers.",
          "stream": false
}'
```

## Conclusion
Awesome work, this is pretty cool stuff! Next up we will work on [intalling Knime](https://github.com/MitchMcCoard/Kalgotra-Agentic-AI-Assignment-Instructions/wiki/Installing-Software#install-knime).

> [!IMPORTANT]
> Reflect briefly on what you've done today. Ask yourself, how is this making me a more competetive candidate? How can I use technology like this at my future job?

## Optional configuration

> [!NOTE]
> Ollama, by default, is always running in the background. I prefer to manually turn it off and on. Below I'll outline how to do that, but it is not necessary for the completion of this assignment.

Disable startup on login:
Ollama for Windows and macOS register as a login item during installation.  You can disable this if you prefer not to have Ollama automatically start.  Ollama will respect this setting across upgrades, unless you uninstall the application.

**Windows**
- In `Task Manager` go to the `Startup apps` tab, search for `ollama` then click `Disable`

**MacOS**
- Open `Settings` and search for "Login Items", find the `Ollama` entry under "Allow in the Background`, then click the slider to disable.
[source](https://github.com/ollama/ollama/blob/main/docs/faq.mdx#how-can-i-stop-ollama-from-starting-when-i-login-to-my-computer)

Now that Ollama doesn't start on login, you'll need to start it (and turn it off) each time you use it.

You can do that by running `ollama serve` in the terminal of your choice. If you run an ollama command before this one, it will automatically run ollama, making it more difficult to turn it off when you are done. When you are finished using Ollama, simply `ctrl+C` to cancel the ollama serve process and turn it off.

If Ollama has been started (either on login or any other means) you can find it's process by using the command `tasklist | findstr ollama` for windows or `ps aux | grep ollama` for mac/linux. Take note of the running process and kill it with `taskkill /PID ####` (Windows) or `kill ####` (mac/Linux) where #### is the process ID number of the ollama serve command.
There may be multiple processes being ran by Ollama, and Ollama serve is like the father of them all. If you kill it, then it will kill all of the others. But if you kill another smaller one, then ollama serve will respawn the other process. So if you find more than one process, try killing it, then look again. If the process has respawned, you killed the wrong process. Kill the other, and check again.
After killing a process, you may need to wait a few moments (less than 20 seconds) for the process to wrap up and terminate.


To see which models are currently loaded into memory use `ollama ps`.

# Install Knime

Installing Knime will be very similar to installing Ollama.
There is a well documented [Instalation Guide](https://docs.knime.com/ap/latest/analytics_platform_installation_guide/) if you have any questions.

> [!NOTE]
> When you go to the [Download page](https://www.knime.com/downloads) you do not need to register to download knime. But you do need to accept the terms.

Be sure to note which type of processor you have, as noted [above](https://github.com/MitchMcCoard/Kalgotra-Agentic-AI-Assignment-Instructions/wiki/Installing-Software#operating-system)

Next, we can start using this new software we've downloaded!
[Next page](https://github.com/MitchMcCoard/Kalgotra-Agentic-AI-Assignment-Instructions/wiki/Meet-Knime)