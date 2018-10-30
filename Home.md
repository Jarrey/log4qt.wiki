1. Introduce Parameter Object; Extract Class;

class Customer {
    private boolean isPreferredCustomer;
    private boolean isViewRequired;
    
    // getter/setter...
}

class DateRange {
    private Date start;
    private Date end;
    // getter/setter...
}

class RoomType {
    private Bed bed;
    private boolean isSmoking;
    // getter/setter...
}

class Preference {
    private MealType meal;
    private RoomType room;
    // getter/setter...
}

public void requestBooking(
        Customer cust, DateRange date, Preference preference);

====================================================================================================

2. Inline Class; Collapse Hierarchy; Move Method; Move Field;

solution 1: remove LegacyCartHandler, merge legacy handle implementation to new
public interface CartHandler {
    public void addToCart(String item);
    public void login(String user, String pass);
    public void checkout();
}

public class NewCartHandler implements CartHandler { 
    // move fields and methods from LegacyCartHandler
    
    public void addToCart(String item) { 
        /* move implementation from LegacyCartHandler */
        /* new implementation */
    }
    public void login(String user, String pass) {}
    public void checkout() {}
}


solution 2: Replace Inheritance with Delegation; use abstract class that can retain LegacyCartHandler
public interface CartHandler {
    public void addToCart(String item);
    public void login(String user, String pass);
    public void checkout();
    // new methods
    public void newMethod();
}

public abstract class AbsCartHandler implements CartHandler {
    public void addToCart(String item) {}
    public void login(String user, String pass) {}
    public void checkout() {}
    public void newMethod() {}
}

public class LegacyCartHandler extends AbsCartHandler {
    @override public void addToCart(String item) {}
    @override public void login(String user, String pass) {}
    @override public void checkout() {}
}
public class NewCartHandler extends AbsCartHandler {
    @override public void addToCart(String item) {}
    @override public void login(String user, String pass) {}
    @override public void checkout() {}
    
    // new method implementation
    @override public void newMethod() {}
}

====================================================================================================

3. Form Template Method; Extract Class; Move Method; Encapsulate Field; Replace Temp with Query; Replace Inheritance with Delegation;

public class Person {
    private Schedule schedule;
    public Schedule getSchedule() {}
    
    public void enroll(Course course) {
        schedule(course);
    }
}
public class Employee extends Person { ... }
public class Student extends Person { ... }

public class Schedule {
    ...
    public void enroll(Course course) {
        if (!this.isFree(course.getTimeSlot())) {
            throw new ScheduleException();
        } else if (this.isCourseFull()) {
            throw new FullException();
        } else {
            this.getAllCourses().add(course);
        }
    }
    
    public boolean isCourseFull() { return this.getCourseCount() >= this.getMaxCourses(); }
}

====================================================================================================

4. Encapsulate Field; Replace Type Code with State/Strategy; Extract Class;

public class Account { ... }
public class SellerAccount extends Account { ... }
public class BuyerAccount extends Account { ... }
public class AdministratorAccount extends Account { ... }

public class Role {
    List<Account> accounts;
    public List<Account> getAccounts() { ... }
    public void setAccounts(List<Account>) { ... }
}
public class SellerRole extends Role { ... }
public class BuyerRole extends Role { ... }
public class SellerAndBuyerRole extends Role { ... }
...

public class User {
    List<Role> roles;
    public List<Role> getRoles() { ... }
    public void setRoles(List<Role>) { ... }
}

====================================================================================================

5. Replace Conditional with Polymorphism; Replace Temp with Query; Extract Class;

public abstract class Accessory { int computePunkness() { return 0; } }

public class Shawl extends Accessory {
    @override 
    public computePunkness() { return 3; }
}

public class LampshadeHat extends Accessory {
    @override 
    public computePunkness() { return 2; }
}

public class ArmyBoots extends Accessory {
    @override 
    public computePunkness() { return 20; }
}

public class BumFlap extends Accessory {
    Color[] colors;
    @override 
    public computePunkness() { 
        if (getColors().equals(Arrays.asList("black", "grey")))
            return 32;
        else // other colors
            return ...;
    }
}

public int computePunkness(Accessory accessory) {
    return accessory.computePunkness();
}
