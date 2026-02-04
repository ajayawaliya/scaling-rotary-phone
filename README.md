# scaling-rotary-phone
...
import random

player_hp = 30
enemy_hp = 25

print("⚔️ A wild Goblin appears!")

while player_hp > 0 and enemy_hp > 0:
    print(f"\nYour HP: {player_hp} | Goblin HP: {enemy_hp}")
    choice = input("Attack or Heal? (a/h): ").lower()

    if choice == "a":
        damage = random.randint(4, 8)
        enemy_hp -= damage
        print(f"You hit the Goblin for {damage} damage!")
    elif choice == "h":
        heal = random.randint(3, 6)
        player_hp += heal
        print(f"You heal yourself for {heal} HP!")
    else:
        print("You hesitate...")

    if enemy_hp > 0:
        enemy_damage = random.randint(3, 7)
        player_hp -= enemy_damage
        print(f"The Goblin hits you for {enemy_damage} damage!")

if player_hp > 0:
    print("\n🏆 You defeated the Goblin!")
else:
    print("\n💀 You were defeated...")
