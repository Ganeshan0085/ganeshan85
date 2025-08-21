import java.util.HashSet;
import java.util.Scanner;

public class CourseRegistrationSystem {
    public static void main(String[] args) {
        System.out.println("2117240070085");
        System.out.println("GANESHAN S");
        System.out.println("--- Course Registration System ---");

        HashSet<String> students = new HashSet<>();
        Scanner sc = new Scanner(System.in);
        int choice;

        do {
            System.out.println("\n--- Menu ---");
            System.out.println("1. Register Student");
            System.out.println("2. Deregister Student");
            System.out.println("3. View Registered Students");
            System.out.println("4. Exit");
            System.out.print("Enter your choice: ");
            choice = sc.nextInt();
            sc.nextLine(); // consume newline

            switch (choice) {
                case 1:
                    System.out.print("Enter student name to register: ");
                    String nameToRegister = sc.nextLine();
                    registerStudent(students, nameToRegister);
                    break;

                case 2:
                    System.out.print("Enter student name to deregister: ");
                    String nameToDeregister = sc.nextLine();
                    deregisterStudent(students, nameToDeregister);
                    break;

                case 3:
                    System.out.println("\nCurrent registered students:");
                    if (students.isEmpty()) {
                        System.out.println("No students registered.");
                    } else {
                        for (String student : students) {
                            System.out.println("- " + student);
                        }
                    }
                    break;

                case 4:
                    System.out.println("Exiting... Thank you!");
                    break;

                default:
                    System.out.println("Invalid choice. Try again.");
            }
        } while (choice != 4);

        sc.close();
    }

    static void registerStudent(HashSet<String> students, String name) {
        System.out.println("Registering student: " + name);
        if (students.contains(name)) {
            System.out.println("Error: Student already registered: " + name);
        } else {
            students.add(name);
            System.out.println(name + " registered successfully.");
        }
    }

    static void deregisterStudent(HashSet<String> students, String name) {
        System.out.println("Deregistering student: " + name);
        if (students.contains(name)) {
            students.remove(name);
            System.out.println(name + " deregistered successfully.");
        } else {
            System.out.println("Error: Student not found: " + name);
        }
    }
}
