Having EntityManager em:

`Course course1 = new Course("Web Services");  `  
`em.persist(course1);  `

`Course course2 = new Course("RESTful Services");  `  
`em.persist(course2);`

By default code  
`course1.setName("Web Services - Updated");`  
`course1.setName("RESTful Services - Updated");`  

would be commited as soon as transaction is over
