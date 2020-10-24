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

If you call clear, all currently managed objects of the EntityManager will be detached and the status is not synchronized with the database. As long as the objects are not explicitly attached again, they are standard Java objects, whose change does not have any effect on the data base.   

In many applications that use Hibernate or JPA, **flush() and clear() are frequently called explicitly, which often has fatal effects on performance and maintainability of the application**. **A manual call of flush() should be prevented by a clear design of the application and is similar to a manual call of System.gc()** which requests a manual garbage collection.  

In both cases, a normal, optimized operation of the technologies is prevented. For Hibernate and JPA this means that generally more updates are made than necessary in the case the EntityManager would have decided about the point in time.