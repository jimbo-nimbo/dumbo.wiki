# updating site  

we store a lastseen and a duration(first its set to a default number) to realize when should we saw a site again.

If in the middle of crawling we get that site we check if its update time is pass : (now > lastseen + duration) so we fetch and parse it again. 

We also store a hash of its content and check whether it changed or not and change the duration in this way : 

(changed : dur = dur/2 , not changed : dur = dur * 2) and a limit for its upper bound and lower bound 