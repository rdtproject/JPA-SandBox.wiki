Similar to enforcing Java GC to clean memory.  
em.flush() enforces committing changes to DB.  
This collides with Hibernate Cache / optimisation features.  
Should be used only according to a very specific use case / app design.