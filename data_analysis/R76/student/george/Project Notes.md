#### This document will be used to collect my thoughts and questions on the NSDF project, as well as to draft and store notes to be uploaded to https://villano-lab.github.io/NSDF-Data/index.html

# To-Do
- Add timeline to APS abstract note (project outline)
- Sort below


AI generated to-do list:
- Update from develop at beginning of session
- Update the Note A entires in "1 - START HERE - map of this folder.md"
  - Is this update talking about updating the status of the posted note (add timeline)? Or something else to be filled out?
  - Note A seems pretty inaccurate and out of date anyway, maybe have Claude update it (or do it manually, preferrable)
  - Ask how/where detector data is stored on my computer, and how it gets referenced
  - Consolidate: (1 and 4), (2, 3, and 5 into something that gives basic template and instructions then more details further in if needed, but all in one place in sensible sections and order), (maybe delete or distribute 6 once done)
- Update section 7 of "4 AI Instructions - EDIT ME.md"
  - What do I have to update here?
- Update section 8 of "4 AI Instructions - EDIT ME.md" (Project outline) (Options are in "6 Project plan - options.md"
  - 
- Make an overall to-do list/timeline (none exists yet, use documents above to start and AI document as reference)
- Decide what happens with Note B and edit the [YOUR TURN] items in the "How will I verify it" and "Next steps" sections of ml-noise-selection-r76.md (That is Note B I believe)
- Analyze the checklist in the "How will I verify it" section (Start with section 1, load the dump) of "noise-template-ml-r76.ipynb"
- Rebuild pipeline in "NEW Noise Trace ID+PSD.ipynb" (dm_cli_env Pyth 3.12.16)
- Delete "noise-template-ml-george.ipynb" after verifying that the r76 one replaces it entirely
- Figure out (Section 9 in "4 AI intructions" and "Things worth deciding or asking early in "6 Project plan" (might be those lsited below, check)
  - Confirm random trigger label is "cuts.random" and the channel map
  - Which R76 series and dumps to use
  - Are there any standard descriptors of "good noise" I should make sure to start with or include, or does "good noise" just depend on how well noise can be removed when using that example?
  - Guide 6 lists a brainstorm status but the note check rejects it (do I care?)


From Note B (The potential second part of the first note pushed:
- Check by eye the traces the methods disagree on (notebook section 4.1).Check it:\
- Check that clean_randoms here is the same event list as Note 9's (both give 101; compare the event numbers).
- Recom (cut off?)
- Rewrite the pipeline in my own notebook (NEW_Noise_Trace_ID+PSD.ipynb), one section at a time, checking each against the AI notebook's output, and making my own choices where I disagree (features, seed definition, how the methods are compared).
- Decide which of the results above I can then state as mine, and which to drop.


- Determine things like false positive rate and analyze model performance
- Compare the PSD template built from the ML-selected noise traces to the one built from the current cut's noise traces, and see if it improves the optimal filter's energy resolution (figure out what that metric actually tells me)
- Start with what I want to present (poster and oral), start with a poster, see where I get stuck






- Traces GAN (reads trace data) Ask Amy
    ?



# General Project Info
Chceks to go through### Terminology/Numbering Scheme
- Does it use the data it says it does
- What are the outputs saying, do they make sense?
- How much did it write about noise template building vs Optimal Filter vs combination
- Read up on Optimal Fi

- 07180827 is series
- 07 means minnesota
- Rest is date. This was August 27th, 2018
- 0000 is  (hr/min?)
- F0001 is first dump of series (Most self-trigger random noise samples come from the 1st dump in series)
