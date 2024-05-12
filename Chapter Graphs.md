# Chapter Graphs

Chapter summary generation is working as well as Chapter Graphs. I went with graphs per chapter as the Graph of the whole hour-long episode was either too generic or a bit overwhelming.

Will reconsider an "overview" graph to let you then drill into topics.

From the Episode view:
![episode](images/episode-view.png)
Open a single Chapter 

![graph 1](images/chap-graph-2.png)
The graph is zoomable. You can also hover over a link to see the relation between nodes

![graph 2](images/chap-graph-1-cu.png)
The devil is in the ~~details~~ links:

## locating video segments

![links](images/link-view.png)

Click a node to view lines in the video where it's mentioned
Click in the transcript to jump to that frame of the video

![follow](images/follow-clicks.png)


## expanding nodes

Click a node to select it, it will show a green [+] sign

![node-select](node-select.png)

Click high-lighted node a second time to expand it:

![node-expand](node-expand.png)

Currently the expansion is generated on the fly, in context of the current topic. If you close the chapter it will disappear though, but also get regenerated when clicked again. I need to improve this to show pre-generated links again from the DB / cache as this quickly gets unwieldy.

It's currently also displaying all links from within any other chapters that mentioned "content" so it gets overwhelming. 

This needs work!
