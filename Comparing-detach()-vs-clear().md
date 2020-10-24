### Having EntityManager em:

`Course course1 = new Course("Web Services");  `  
`em.persist(course1);  `

`Course course2 = new Course("RESTful Services");  `  
`em.persist(course2);`

By default code  
`course1.setName("Web Services - Updated");`  
`course1.setName("RESTful Services - Updated");`  

would be auto-commited as soon as transaction is over.  

### The same two lines plus detach():  
`course1.setName("Web Services - Updated");`  
`course1.setName("RESTful Services - Updated");`  

### The same two lines plus clear():  
`course1.setName("Web Services - Updated");`  
`course1.setName("RESTful Services - Updated");`  
