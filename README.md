using System;
using System.Collections.Generic;
using System.Linq;

namespace StartupTeam
{
    public interface IManager { int GetSubordinatesCount(); }

    public abstract class Employee(string name, int exp, decimal baseSalary)
    {
        public string Name { } = name;
        public abstract decimal CalculateSalary();
        public virtual string GetInfo() => $"Ім'я: {Name}, Досвід: {exp} р., ЗП: {CalculateSalary():C}";
    }

    public class Manager(string name, int exp, decimal salary, int subs) : Employee(name, exp, salary), IManager
    {
        public override decimal CalculateSalary() => baseSalary + (subs * 500);
        public int GetSubordinatesCount() => subs;
        public override string GetInfo() => base.GetInfo() + $" (Менеджер, підлеглих: {subs})";
    }

    public class Engineer(string name, int exp, decimal salary) : Employee(name, exp, salary)
    {
        public override decimal CalculateSalary() => baseSalary + (exp * 1000);
    }

    public class Intern(string name, int exp, decimal salary) : Employee(name, exp, salary)
    {
        public override decimal CalculateSalary() => baseSalary;
    }

    class Program
    {
        static void Main()
        {
            Console.OutputEncoding = System.Text.Encoding.UTF8;

            var emps = new List<Employee> {
                new Manager("Олександр", 10, 30000, 5),
                new Engineer("Дмитро", 5, 25000),
                new Intern("Анна", 0, 10000)
            };

            emps.ForEach(e => Console.WriteLine(e.GetInfo()));

            Console.WriteLine("\n=== Менеджери ===");
            foreach (var m in emps.OfType<IManager>())
                Console.WriteLine($"У менеджера {(m as Employee)?.Name} підлеглих: {m.GetSubordinatesCount()}");

            Console.WriteLine($"\nСередня ЗП: {emps.Average(e => e.CalculateSalary()):C}");
            Console.WriteLine($"Макс ЗП: {emps.MaxBy(e => e.CalculateSalary())?.Name}");
        }
    }
}
