# Day 19

As a short reminder you can find what I'm working on in the next few days in the [Day 17](https://github.com/C4X2/ViewTube/wiki/Dev-Journal-Day-17) journal. As per what I assigned myself today that was:





Of which I did none of that. I wanted to first add jsp tags to all my jsp pages but for some reason my index.jsp does not support the use of jsp logic. I beleive this is due to the fact that in the web.xml DispatchServlet is making the index.jsp a static resource rather than a dynamically generated one. This is very problematic for the future of the development of the application that some pages bypass the JVM compliation but as I tried to fix it, but splitting up the servlets, implementing my own dispatcher and changing the logic behind the servlet, nothing worked. I will work on this more tomorrow or just stick to the list I already have going.

This development paradigm is slightly more frustrating than I would like, but I am determined to learn it to the best of my ability.