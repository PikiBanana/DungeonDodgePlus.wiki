# Editing Enchantments in Dungeon Dodge Plus (DD+)

This guide will help you add or update enchantments in the `enchantments.json` file for **Dungeon Dodge Plus (DD+)**. You don’t need to know how to code or use Git—follow these simple steps!

---

## Prerequisites

### GitHub Account

- A GitHub account is required to contribute.\
  [Sign up for GitHub](https://github.com/) if you don’t already have an account.

---

## Step-by-Step Instructions

### 1. Navigate to the Enchantments File

Go to the [enchantments.json file](https://github.com/PikiBanana/DungeonDodgePlus/blob/master/src/main/resources/enchantments.json) on GitHub.

Click the **pencil icon** in the top-right corner to start editing.

![image](https://github.com/user-attachments/assets/e7c43635-200a-4ad2-8792-55261f018d1c)

If prompted, click the green **Fork this repository** button. This will create a personal copy of the repository where you can make changes.
![image](https://github.com/user-attachments/assets/8fd0c455-047e-4725-8be3-1cd3e5ca3eaf)

---

### 2. Edit the Enchantments List

The enchantments file uses JSON format. Each entry is written as:

```json
"enchantment_name": "max_level_in_roman_numerals"
```

- **`enchantment_name`**: A unique name for the enchantment, all lowercase, with underscores (`_`) instead of spaces.
- **`max_level_in_roman_numerals`**: The maximum level of the enchantment in Roman numerals. For enchantments with only one level, leave the value as empty quotes (`""`).

#### Example

To add an enchantment named `showcase_for_wiki` with a maximum level of `V`:

```json
"showcase_for_wiki": "V"
```

---

### 3. Save Your Changes

1. Once your edits are done, scroll to the top and click the green **Commit Changes** button.

![image](https://github.com/user-attachments/assets/21d30ac4-09d2-4a4c-bf88-c5840dc928af)

2. Write a short, descriptive commit message explaining your changes (e.g., “Added showcase\_for\_wiki enchantment”).
3. If desired, provide more details in the extended description box.

![image](https://github.com/user-attachments/assets/44504732-16ec-42e2-8c2f-7d2cb15fbad1)


---

### 4. Submit a Pull Request

1. After committing your changes, click **Propose changes**.
2. On the next screen, click **Create pull request**.
3. Add a title and optional description explaining your additions or changes, then submit the pull request.

![image](https://github.com/user-attachments/assets/a383a697-6b12-467f-93f6-426db018080c)


---

## Final Steps

Once your pull request is submitted, it will be reviewed and approved by the repository maintainer. Once approved, your enchantment will be added to the mod!

🎉 Congratulations on contributing to Dungeon Dodge Plus! 🎉

---