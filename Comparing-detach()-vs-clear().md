### Having EntityManager em:

`Course course1 = new Course("Web Services");  `  
`em.persist(course1);  `

`Course course2 = new Course("RESTful Services");  `  
`em.persist(course2);`

By default botch changes  
`course1.setName("Web Services - Updated");`  
`course2.setName("RESTful Services - Updated");`  

would be auto-commited as soon as transaction is over.  

### The same two lines plus detach():  
`course1.setName("Web Services - Updated");`  
`em.detach(course1);`  
`course2.setName("RESTful Services - Updated");`  

Now auto-commit would work only for course2, as course1 is not tracked by em anymore.

### The same two lines plus clear():  
`course1.setName("Web Services - Updated");`  
`em.clear();`  
`course2.setName("RESTful Services - Updated");`  

A bomb which detaches everything from em. None of the objects are tracked by em anymore.