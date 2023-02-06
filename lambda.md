
```
/**
 * REF https://matthung0807.blogspot.com/2017/09/java-lambda.html
 */
public class Sample {

    @Test
    public void sample1() {
        InterfaceA a1 = new InterfaceA() {
            @Override
            public void todo() {
                System.out.println("a1");
            }
        };
        a1.todo(); // print a1

        InterfaceA a2 = () -> {
        };
        a2.todo();

        InterfaceA a3 = () -> System.out.println("a3");
        a3.todo(); // print a3
    }

    @Test
    public void sample2() {
        InterfaceB b1 = s -> System.out.println(s);
        b1.todo("b1"); // print b1
    }

    @Test
    public void sample3() {
        InterfaceC c1 = (x, y) -> System.out.println("x-" + x + ",y-" + y);
        c1.todo(1, 2); // print x-1,y-2
    }

    @Test
    public void sample4() {
        InterfaceD d1 = () -> "d1";
        System.out.println(d1.todo()); // print d1
    }

    @Test
    public void sample5() {
        InterfaceE e1 = (x, y) -> x + y;
        System.out.println(e1.todo(1, 2)); // print 3
    }

    public interface InterfaceA {
        void todo();
    }

    public interface InterfaceB {
        void todo(String str);
    }

    public interface InterfaceC {
        void todo(int x, int y);
    }

    public interface InterfaceD {
        String todo();
    }

    public interface InterfaceE {
        int todo(int x, int y);
    }
}
```
