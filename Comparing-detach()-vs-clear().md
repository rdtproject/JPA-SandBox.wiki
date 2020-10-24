Having EntityManager em:

Course course1 = new Course("Web Services");
em.persist(course1);

Course course2 = new Course("RESTful Services");
em.persist(course2);

course1.setName("Web Services - Updated");
course1.setName("RESTful Services - Updated");