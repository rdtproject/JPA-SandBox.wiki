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
    }

will end up auto-committing of course 2.
Course 1 after refresh has synchroized state with DB, so no update to be done.

Sometimes we face situation where we application database is modified with some external application/agent and thus corresponding hibernate entity in your application actually becomes out of sync with it’s database representation i.e. having old data. In this case, you can use session.refresh() method to re-populate the entity with latest data available in database.