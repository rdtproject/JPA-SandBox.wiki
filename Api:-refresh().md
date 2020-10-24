Code as below


     public void playWithEntityManager() {
        Course course1 = new Course("Web Services");  
        em.persist(course2);  

        Course course2 = new Course("RESTful Services");  
        em.persist(course2);  

        em.flush();  

        course1.setName("Web services - updated");  
        course2.setName("RESTful Services - updated");  

        em.refresh(course1);  

        LOGGER.info("playWIthEntityManager - stop");  
    }