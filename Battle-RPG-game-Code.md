The Battle Code:

class Battle
{
    public static void IsHeroDead(Hero hero) { if (hero.health <= 0) { Console.Clear(); Console.WriteLine("Looks like you are dead!"); Console.WriteLine("Better luck next time!"); Console.ReadLine(); Environment.Exit(0); } }
    public static void PrintTheStats(Person person1, Person person2) { person1.PrintStats(); Console.WriteLine(""); person2.PrintStats(); Console.WriteLine(""); }

    public static void WithBandit(Hero hero, Bandit bandit)
    {
        while (bandit.health > 0 && hero.health > 0)
        {
            PrintTheStats(bandit, hero);

            hero.YourTurn(hero.Choice(), bandit);

            if (bandit.health > 0)
            {
                bandit.BanditTurn(bandit.EChoice(), hero);
                IsHeroDead(hero);
            }

        }

        Console.WriteLine("{0} was killed!", bandit.name);
        Console.ReadLine();
        Console.Clear();
    }

    public static void WithKnight(Hero hero, Knight knight)
    {
        while (knight.health > 0 && hero.health > 0)
        {
            PrintTheStats(knight, hero);

            hero.YourTurn(hero.Choice(), knight);

            if (knight.health > 0)
            {
                knight.KnightTurn(knight.EChoice(), hero);
                IsHeroDead(hero);
            }
        }

        Console.WriteLine("{0} was killed!", knight.name);
        Console.ReadLine();
        Console.Clear();
    }

    public static void WithDragon(Hero hero, Dragon dragon)
    {
        while (dragon.health > 0 && hero.health > 0)
        {
            PrintTheStats(dragon, hero);

            hero.YourTurn(hero.Choice(), dragon);

            if (dragon.health > 0)
            {
                dragon.DragonTurn(dragon.EChoice(), hero);
                IsHeroDead(hero);
            }
        }

        Console.WriteLine("{0} was killed !", dragon.name);
        Console.ReadLine();
        Console.Clear();
    }
}
public class Person
{
    public string name; public int attack; public int health;

    public Person(string _name, int _attack, int _health)
    {
        name = _name;
        attack = _attack;
        health = _health;
    }

    public void PrintStats()
    {
        Console.WriteLine("{0} stats:", name);
        Console.WriteLine("");
        Console.WriteLine("Attack value is: {0}", attack);
        Console.WriteLine("Health value is: {0}", health);
    }

    public void NormAttack(Person target)
    {
        target.health -= attack;
    }
}