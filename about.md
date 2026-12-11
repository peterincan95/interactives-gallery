# On Making Maps with Robots

## What is this project?

Like a lot of cartographers, I've spent the last several months watching my social media feeds fill up with increasingly impressive examples of vibe-coded mapping and data-vis projects. After talking to some friends and colleagues about how they have been exploring the incorporation of AI tools in their GIS and cartography workflows, I decided it was time to temper my anxiety and explore what this strange new world offers.
I've used AI tools to a limited extent for several years, but  it's been largely restricted to writing Python scripts for processing data. I've have been largely largely resistant to letting them anywhere near the actual design side of the process.

For this project, I decided to take a series of maps and datasets that I've worked with in the past and turn them into interactive published web apps that would allow users to explore the data in a curated way.

My goal was to see if I could use these tools in a careful and responsible way to make things that I still feel a sense of creative ownership over. I really like Giorgia Lupi's piece [*In Defense of the Detour: On Craft, A.I. and what gets lost when we skip the slow part*](https://www.nytimes.com/interactive/2026/09/27/opinion/ai-art-creativity.html), and I wanted to see if I could incorporate AI into a cartographic design workflow while still maintaining the slow, playful iteration that makes the creative process so enjoyable for me, and feeling like my personal style isn't being lost.

I'm still mulling over what I've learned and where I'm going to take things from here, but briefly, here are a few preliminary takeaways.

## What tools did you use?

Claude Code using the Opus 5.5 model was my primary AI coding tool for this project (I wrote essentially no code on my own, making limited edits to AI-generated files). I also used ArcGIS Pro and Online to prototype maps, and Figma to mock up designs. Many of these apps are interactive adaptations of animations and visualisations I've previously made with Blender, so I also used renders from those projects as style references.

## What did you learn?

- **This workflow has been great for making exploratory experiences:** One of my favourite parts of the cartographic process is when I'm playing around with filters and symbology to try to suss out where the interesting story threads are in a dataset that I want to pull on. With this project I was able to produce data exploration apps that are very specifically tailored for a certain dataset. I found myself regularly stumbling on ideas for new maps as I was iterating on the interactive experience.
- **Where does my sense of authorship lie?:** To me this is the key question. I want to feel like I have made a thing, not guided another entity as it makes a thing for me. There were a couple of projects that I started where I found myself slowly slipping from the role of a designer to the role of a director. In those cases I found myself almost instantly losing interest in the project. For the successful projects, I found the parts of the process where I wanted to keep control over the design and found ways to hold onto them.
- **Keep a tight, short iteration loop:** The idea of "one-shotting" a finished application has very little appeal for me. I found it easiest to maintain control of the finished product if I implemented features one at a time and made sure to leave room to test and experiment in between prompts. This also prevented the assistant from running away with the design and coming back with something functional, but impersonal.
- **A prompting-only workflow for cartography ain't it:** When it came time to work on things like symbology, colour, typography, and layout, back-and-forth prompting felt inefficient and exhausting, and tended to lead to handing more creative control to the AI out of sheer frustration. When I work with other human designers, we share feedback in ways beyond back-and-forth conversation: making sketches, sharing our screens, sometimes hopping into each other's projects to tinker around. I tried to find ways to input my designs into these projects in the same way:
  - Instructing the AI to create a config file where all the parameters I wanted to be able to tweak were exposed and neatly organised.
  - Mocking up designs in Figma and supplying the AI with screenshots from maps I made in Blender or ArcGIS Pro. Then being explicit about how to use those design references ("copy this colour scheme exactly.")
  - Deciding which parameters I wanted direct control over and having the assistant build helper apps and control panels to input them. Ultimately I ended up building a simple editor overlay that let me drill in and tinker with symbology, copy and styling where I wanted to.
- **Leave room to breathe:** It's really easy to fall down the rabbit hole of "just one more feature". It was important to take some time to test out each iteration, and sometimes leave a project to rest for a few days, then come back to it with fresh eyes.
- **There's no going back (at least for some tasks):** At various points since getting into cartography, I've thought "this'll be the year that I buckle down and learn Python." Or learn JavaScript. Now I know that's never going to happen. Likewise I don't see myself ever opening a drag-and-drop website editor or data-vis tool again. When it comes to coding, it's hard to imagine that AI won't be heavily involved going forward. 

## The siren's call is strong

Usually when I have a creative project it goes something like this: I have a vision of a finished project in my head. As I start to make it I run into the limitations of the tools I'm working with, or my own ability to use them, and end up needing to be content with a finished product that is maybe 80% of the way to the thing that existed in my head. With these projects I found myself making things that were 95%+ of the way to the thing that was in my head, and I was making them in a fraction of the time. It's a thrilling feeling. And a deeply unsettling one. 

I've ended up with a gallery of apps that I do feel proud of, and that I was able to inject my creative vision into much more effectively than I was expecting. That said, I can't help but wonder what's going to happen now that anyone can mass-produce these on an industrial scale. What makes a map special? How is that going to change?

Similarly, it's made me think about what makes a cartographer special. To be an expert in this field (as in any field) is to be an expert in countless little things. You need expertise in finding data, wrangling it, storytelling, symbology, typography, colour, layout etc. etc. etc. By using these tools, I find myself ceding bits and pieces of that expertise a little bit at a time. There is still a list of things that make me an expert in what I do, but that list feels notably shorter than it did a month ago.

At this point, I think I'm going to take a step back and put a pause on this particular project, at least for now. I'm sure I'll be back. These tools are part of the way I work now, like it or not. I feel like I've been able to maintain creative control over my work better and more easily than I expected on these projects which has been a pleasant surprise. But the temptation is always there to hand just a little bit more control over. To move just a little bit faster.

But for now, I think maybe I'm going to paint something. Or take a hike. This rabbit hole is deep, and no one knows what's at the bottom. It can feel like everything in the universe is pushing us deeper, faster. Telling us that it's inevitable, that it's essential to our careers to commit to these tools fully and immediately. If this project has taught me anything, it's that measured introspection is essential to learning any new tool, especially one that is radically changing how you work. Pause to take stock of what tools you're using and how you're using them. Which parts are making you a better designer? Which parts aren't?

Remember that you don't need to use it every day. 

Remember that you don't need to make things without thinking. 

Take a beat, 

Remember to breathe.


## Wait, who are you again?

Hi! I'm Peter. I'm a cartographic designer with the Creative Lab at Esri. I make maps. I  post most of my work [here](https://peteratwoodprojects.wordpress.com/), or [here](https://www.linkedin.com/in/peter-atwood-60b9ba18a/). If you're interested in learning more about the project, or any of the apps here, or if you're interested in sharing how you're navigating these uncertain waters, please don't hesitate to get in touch!

—Peter Atwood, Dec 2026

