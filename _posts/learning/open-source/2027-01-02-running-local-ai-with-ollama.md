---
title: "Running AI Locally on Your Own Machine"
date: 2027-01-02 20:47:00 +0700
categories: [Guide]
tags: [Linux, Local, AI]
image: /assets/img/posts/running-local-ai-with-ollama/banner.webp
alt: "ollama mascot saying me eat ram"
description: "Quick guide on how to set up and run local AI with Ollama"
learning: true
course: "Open Source"
mermaid: true
pin: false
---

## **What is Ollama?**
> Check out [Ollama](https://ollama.com/)
{: .prompt-tip}

**Ollama** is an open source "tool" that enables you to easily run Large Language Models (LLM) with your own resources!

To safe you from reading this whole guide, and for people who just want to know the meat of the guide, below are the topics that I will cover:
1. How to install Ollama
2. How to pull an open model from Ollama 
3. How to run the model
4. Configuring Ollama
5. Making a custom model

---

## **What Device Will I Be Using?**

The device that I'll be running the local model is a laptop with the specifications as written below:

### **Thinkpad X1 Carbon Gen 9**
{: style="text-align: center;"}

<div align="center" markdown="1">

| Component | Specification |
|:---:|--|
| CPU | 11th Gen Intel® Core™ i7-1185G7 |
| RAM | 32GB |
| GPU | Intel® Iris® Xe Graphics |
| OS | Fedora Linux 45 (Workstation Edition) |
| Kernel | Linux 7.3.11-300.fc45.x86_64 |

</div>

---

## **How Can AI Be Run Locally With Ollama?**

With Ollama, when you pull (which is the same as downloading) an open model from the Ollama model list, you can run them with your own resources, such as your GPU, CPU, RAM.

When you run Ollama, it will start a background instance on `http://localhost:11434`, and if you run it through the CLI, you can start chatting with the model.

The simple flow if you want to start using Ollama is basically like this:

```mermaid
flowchart LR
    A["Install Ollama<br/>(if not installed)"] --> B["Pull a model"]
    B --> C["Run the model"]
    C --> D["<b>Ask stuff</b>"]
    D --> E{"Happy with<br/>the response?"}
    E -->|ask again| D
    E -->|no, try another model| B
    E -->|yes, but want my own version| F["Create a Modelfile"]
    F --> G["Build it with<br/>ollama create"]
    G -->|run custom model| C
```

---

## **Install Ollama**
> Check out **Ollama Download Page** [Mac OS](https://ollama.com/download/mac), [Linux](https://ollama.com/download/linux) and [Windows](https://ollama.com/download/windows)
{: .prompt-tip}

> Note: Ollama provides manual installation for MacOS and Windows by using `.dmg` and `.exe`
{: .prompt-info}

![Ollama Download Page](/assets/img/posts/running-local-ai-with-ollama/capture0.webp)
_Ollama Download Page_

```sh
#MacOS install command
curl -fsSL https://ollama.com/install.sh | sh

#Linux install command
curl -fsSL https://ollama.com/install.sh | sh
 
#Windows install command
irm https://ollama.com/install.ps1 | iex
```

After installing Ollama, you can check if it's fully installed by running this command:

```sh
ollama -v
```

![Ollama Verify Installation](/assets/img/posts/running-local-ai-with-ollama/capture1.webp)
_Ollama Verify Installation_

---

## **Pull Open Model**
> Check out [Ollama Model Lists](https://ollama.com/search)
{: .prompt-tip}

With Ollama fully installed, now we can start pulling model that we want to try. You can check which models that are available from the Ollama Model list, and just pick your model.

In the model page, make sure to pick the **Local** model so that you fully run it locally.

![Ollama Model Page](/assets/img/posts/running-local-ai-with-ollama/capture2.webp)
_Ollama Model Page_

![Ollama Model Local Page](/assets/img/posts/running-local-ai-with-ollama/capture3.webp)
_Ollama Model Local Page_

![Model Example Detail Page](/assets/img/posts/running-local-ai-with-ollama/capture4.webp)
_Model Example Detail Page_

You can pull a model by running this command:

```sh
ollama pull <insert model>
```

![Ollama Pulling Model](/assets/img/posts/running-local-ai-with-ollama/capture5.webp)
_Ollama Pulling Model_

Now you can verify if the model is fully installed and available to use by running this command:

```sh
ollama list
```

![Ollama Pulled Model List](/assets/img/posts/running-local-ai-with-ollama/capture6.webp)
_Ollama Pulled Model List_

---

## **Run Model**

There are several ways to run the pulled model, but in this guide, I will cover using two methods:
1. CLI
2. Alpaca GUI

### CLI Method

Running the model with CLI is probably the simpler method. You'll know the chat is ready when the prompt turns into `>>>`. You can start it by running this command:

> Please choose the model that you can run with the resource you have, check the size/usage section on each model
{: .prompt-warning}

```sh
ollama run <pulled model>
```

![Ollama CLI](/assets/img/posts/running-local-ai-with-ollama/capture7.webp)
_Ollama CLI_

> **CONGRATS!** this is your first Local AI prompt!, RUNNING WITH YOUR OWN RESOURCES!
{: .prompt-tip}

Basically, this guide ends here, you can try other model by pulling model, and running them, but if you're not comfortable with CLI, there is some ways!.

and if you still want to dive deeper, of course theres also a way to customize your model, and configure it to what you need it to do. If thats what you want, you can continue this guide hehehe.

---

### Alpaca GUI Method
> Check out [Alpaca](https://flathub.org/en/apps/com.jeffser.Alpaca)
{: .prompt-tip}

Ok if you're not comfortable using CLI to talk with your model, you can try **Alpaca**! there is also other alternatives like [Open Web UI](https://openwebui.com/) and [LM Studio](https://lmstudio.ai/). Since im on Fedora workstation (Alpaca native linux) and want to keep it pretty simple, Alpaca fits this.

You can download Alpaca from the Flathub or by running this command:

![Alpaca Flathub](/assets/img/posts/running-local-ai-with-ollama/capture8.webp)
_Alpaca Flathub_

```sh
#install command
flatpak install flathub com.jeffser.Alpaca

#run command
flatpak run com.jeffser.Alpaca
```

![Installing Alpaca Flathub](/assets/img/posts/running-local-ai-with-ollama/capture9.webp)
_Installing Alpaca Flathub_

After installing and running Alpaca (either by using CLI or just opening Alpaca) you'll begin the initial setup on Alpaca.

![Alpaca Welcome Guide](/assets/img/posts/running-local-ai-with-ollama/capture10.webp)
_Alpaca Welcome Guide_

Since we'll be using Ollama, after clicking **Begin Guide**, of the two options, pick **Connect to External Server** and choose **Ollama (External)**)

![Alpaca External Server](/assets/img/posts/running-local-ai-with-ollama/capture11.webp)
_Alpaca External Server_

![Alpaca Ollama External](/assets/img/posts/running-local-ai-with-ollama/capture12.webp)
_Alpaca Ollama External_

After choosing Ollama external, you'll be given a new window that let you configure the instance, click **Save** if you're done configuring.

![Alpaca Ollama Instance](/assets/img/posts/running-local-ai-with-ollama/capture13.webp)
_Alpaca Ollama Instance_

Finally, open the **Model Manager**. Since we've already pulled a model, they will show up here.

![Alpaca Model Manager](/assets/img/posts/running-local-ai-with-ollama/capture14.webp)
_Alpaca Model Manager_

![Alpaca Model List](/assets/img/posts/running-local-ai-with-ollama/capture15.webp)
_Alpaca Model List_

![Alpaca Chat](/assets/img/posts/running-local-ai-with-ollama/capture16.webp)
_Alpaca Chat_

---

## **Configure Ollama**

Now, that you've started running and using your local AI, you may want to configure it beyond the default settings.

On Linux you can do this by running this command:

```sh
sudo systemctl edit ollama.service
```

Just edit on the section between the comment, so your configuration will not be deleted.

![Ollama Service Configure](/assets/img/posts/running-local-ai-with-ollama/capture17.webp)
_Ollama Service Configure_

To check which variable is supported, and what things you can configure for Ollama, you can run this command:

```sh
ollama serve --help
```

![Ollama Serve Help](/assets/img/posts/running-local-ai-with-ollama/capture18.webp)
_Ollama Serve Help_

Now just set up the configuration that you want, here I'll change the context length from the default `4096` to `8192`

![Ollama Service Edited](/assets/img/posts/running-local-ai-with-ollama/capture19.webp)
_Ollama Service Edited_

After you're done configuring, you can verify it (in this case editing context length) by running this command:

```sh
ollama ps
```

![Ollama Model Status](/assets/img/posts/running-local-ai-with-ollama/capture20.webp)
_Ollama Model Status_

---

## **Ollama Modelfile**
> Check out [Ollama Modelfile Documentation](https://docs.ollama.com/modelfile)
{: .prompt-tip}

So you've tried running local AI, and now you want to make it your own customized version, with Ollama, you can do this by using **Modelfile**.

Modelfile lets you create your own custom model using the base model that you've pulled.

Ok now, first you'd want to create a file named `Modelfile`, if you're on Linux just run this command:

```sh
touch Modelfile
```

![Creating Modelfile](/assets/img/posts/running-local-ai-with-ollama/capture21.webp)
_Creating Modelfile_

So after creating a file called `Modelfile`, you can start configuring what you'd want your new model to do, for this guide, I'll make a new model that will just reply any question with a "Quack" to keep it simple.

```sh
FROM deepseek-r1:1.5b

PARAMETER temperature 0

SYSTEM """
You are a duck. Reply to every message with exactly one word: Quack
Never explain, translate or add anything else.
"""
```

This modelfile will make it so that the model will be less more consistent since the temperature is 0.

![Configuring Modelfile](/assets/img/posts/running-local-ai-with-ollama/capture22.webp)
_Configuring Modelfile_

![Configured Modelfile](/assets/img/posts/running-local-ai-with-ollama/capture23.webp)
_Configured Modelfile_

Now in the same directory that you created the Modelfile, you run this command:

```sh
ollama create <new-model-name> -f Modelfile
```

![Customized Model](/assets/img/posts/running-local-ai-with-ollama/capture24.webp)
_Customized Model_

![New Customized Model](/assets/img/posts/running-local-ai-with-ollama/capture25.webp)
_New Customized Model_

> The model that I use here is DeepSeek, which is trained to reason before answering, if you want a quicker answer without the AI reasoning first, try another AI model.
{: .prompt-tip}

And it's done, you've run your own customized AI model.

---

## Final Thought on Local AI

I like it, you can explore so many things that were previously unavailable/hard to do, with Ollama, you can easily try them.

But to be fair, for heavy workload, in my opinion the frontier AI still has it's place, but sooner or later, there will be more optimized AI and you can run them with a more optimized resource usage.

Thank you.
