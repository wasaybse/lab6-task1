Create three threads by implementing thread synchronization block through 3 locks. (Hint: Apply un-sequenced lock to analyze deadlock and solve it through provided solution:

    public class Wasay4 {
    public static Object LockA = new Object();
    public static Object LockB = new Object();
    public static Object LockC = new Object();
    public static void main(String args[]) {
        ThreadSolution t1 = new ThreadSolution("Wasay");
        ThreadSolution t2 = new ThreadSolution("001");
        ThreadSolution t3 = new ThreadSolution("Thread-3");
        t1.start();
        t2.start();
        t3.start();
    }
    private static class ThreadSolution extends Thread {
        private String name;
        public ThreadSolution(String name) {
            this.name = name;
        }
        public void run() {
            synchronized (LockA) {
                System.out.println(name + " acquired Lock A");
                try {
                    Thread.sleep(10); 
                } catch (InterruptedException e) {}

                
                synchronized (LockB) {
                    System.out.println(name + " acquired Lock B");

                    try {
                        Thread.sleep(10);
                    } catch (InterruptedException e) {}
                    
                    
                    synchronized (LockC) {
                        System.out.println(name + " acquired Lock C");
                        
                        System.out.println(name + " released all Locks");
                    }
                }
            }
        }
    }
    }
