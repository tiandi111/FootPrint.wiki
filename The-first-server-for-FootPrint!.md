Hello forks! In this page, I will record how I build the first server for our app and some little problems I met during this process. 

### 1. First server with go
I've been interested in go language for a while and I'm going to use Go as primary language in my next internship. Thus, I think this is a good opportunity to get familiar with GO and server side programming. Go is a perfect language for server side programming because of its good support for concurrency. It uses go routines instead of threads to handle concurrent requests which need much less space and time than threads and can easily communicate between different routines. More information can be found here: https://golangbot.com/goroutines/.

It is super easy to build a server with go. All we need to do is to write our own request handler and call a server listener function and go will automatically listen on that port. There are two listener http.ListenAndServe and http.ListenAndServeTLS which create a HTTP server and a HTTPS server respectively. Since we don't have a HTTPS certificate yet, I use the former.

### 2. Amazon Lightsail
I choose the Amazon Lightsail as our first cloud server. Developers interact with the server by creating new terminals. I'm satisfied with the programming environment but there are two problems annoy me a lot: 1) If you don't operate on that terminal for a while, the server will automatically cut off the connection. They provide a "Reconnect" option but every time I reconnect with the server, I can't type in any commands on the terminal so I have to create a new terminal which is stupid :(. 2) The server process be terminated by the server after 30 minutes . If you've found and solutions to these two problems, please leave a comment or contact with me!

### 3. Http and Https
The next step is to connect our app with the server. Google provides a code sample https://developer.android.com/training/basics/network-ops/connecting#http-client here to show how to create a Https connection with a given url. It creates a dedicated fragment to handle the Http request in an independent thread. After requests are responded, the content received is sent to the main thread to update UI. 
Here, I didn't notice that the code created a HTTPS instead of HTTP connection which yields exception if the given url starts with http. This little bug took away 4 hours from my life :(. 
In current stage, we can just use HTTP to test our app and server. But in the future, we definitely need to upgrade to HTTPS to ensure the security for users.

### 4. Some thoughts
感想就用中文写好了。今天是2019年3月26日，再过两天就是我到美国的第七个月了。也是我决定转行到软件开发的第七个月。这七个月可以说是我一生中过得最充实、最有激情也最痛苦的七个月。我是一个执念比较深的人，对自己认准的目标会不顾一切的付出。我在半年的时间里刷了500多道leetcode练习题，并且闲暇时间自学了算法、数据结构、操作系统以及Java和Go两门语言。这半年来过的很累，每天工作学习12个小时以上，但是心里不觉得累，因为有盼头，总觉得自己第一个学期就能做到别人做不到的事情，找到一份美国大公司的实习。我可能是执念有点太深了，所以第一学期拿不到面试的时候很痛苦，第二学期面试一个接一个失败更加的痛苦。前几天收到facebook拒信的时候可以说心都碎了。两个月高强度的刷题，放弃了健身，放弃了成绩，每天晚上都因为紧张睡不着，常常是看到天亮的第一缕光线才渐渐入睡。我没谈过恋爱，但我能想象，为一个人付出一切可能也就是这样吧。所以拿到拒信的时候我真的忍不住痛哭。我不是因为被拒绝而哭，而是想起一个个奋斗的夜晚，想起凌晨三四点刷题的自己，觉得心疼。身边的人觉得不可思议，刷了500个题还没过面试，也肯定有人觉得我蠢。我也一直觉得自己蠢，从高中时候起，就是别人学一小时，我学两小时才能达到一样的效果。但老天爷是公平的，给了我不高的智商，但是给我耐操的身体和干不死的精神。高考那会每天三点睡，六点去上课，我坚持了两个多月，最后从班级倒数冲到了前十。好几次下楼的时候都要摔倒在地上。我觉得我成长到24岁不容易，感觉像过了一辈子。我觉得我成长的环境很好，所有的家人都喜欢我，关心我，所以可能造成了我这种自我的性格。但我。。。
待续