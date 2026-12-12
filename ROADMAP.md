# 🦀 Crab Crawl

A text adventure in the terminal. You play a small crab who falls into a cave
under the beach. You explore rooms, fight cave creatures, pick up loot and save
your progress, all in Rust that you write yourself.

By the end, a session looks something like this:

```
Welcome to Crab Crawl!
What is your crab's name? > Pinchy

== Tide Pool Entrance ==
Salt water drips from the ceiling. Tunnels lead north and east.
You see: a Small Potion

> take potion
Pinchy picks up the Small Potion.

> go north
== Glowworm Hall ==
A Cave Rat blocks your path! (HP 8)

> attack
You pinch the Cave Rat for 4 damage!
The Cave Rat bites you for 2 damage. (HP 18/20)

> save
Game saved.
```

---

## How to use this roadmap

- Do the milestones **in order**. Each one teaches a few Rust ideas, and the next one depends on them.
- Each milestone has a **Goal**, a list of things **You'll learn**, a **Done when** checklist, and **Hints**. The hints name the tools you need but don't give you code.
- Read the linked chapter of [The Rust Book](https://doc.rust-lang.org/book/) **when you get stuck**, not before. Try first.
- **Read compiler errors all the way through.** Rust's error messages often tell you exactly what to change. They're your teacher, not your enemy.
- Run `cargo clippy` now and then. It suggests more idiomatic ways to write things.
- Commit after each milestone (`git add . && git commit -m "Milestone N"`). Cargo already set up git for you.
- If you get stuck, ask for a hint at one of three levels: **nudge**, **explain the concept**, or **show a tiny example that isn't from this game**.

### Project layout

```
crab_crawl/
├── Cargo.toml        project settings and dependencies
├── ROADMAP.md        this file
└── src/
    ├── main.rs       entry point and game loop (start everything here)
    ├── player.rs     ┐
    ├── world.rs      │ empty for now: at Milestone 6 you'll move
    ├── command.rs    │ code from main.rs into these files
    ├── monster.rs    │
    ├── item.rs       │
    └── save.rs       ┘
```

The module files are **not connected yet**. Rust only compiles a file once
`main.rs` declares it, so they won't cause errors. Write everything in
`main.rs` first, then split it up at Milestone 6.

---

## Milestone 0: Hello, crab

**Goal:** Make sure your tools work.

**Done when:**
- [ ] `cargo run` prints "Hello, world!"
- [ ] You changed it to print `Welcome to Crab Crawl!` and ran it again
- [ ] VS Code has the **rust-analyzer** extension installed, and hovering over things shows their types

**Also try:** `cargo check` (fast, compiles without running) and `cargo build`. Find where the built `.exe` ends up.

---

## Milestone 1: The game loop

**Goal:** Show a `> ` prompt, read what the player types, and respond. Repeat until they type `quit`.

**You'll learn:** `let` vs `let mut`, `loop`, `String` vs `&str`, reading from stdin, `match` on strings.

**Done when:**
- [ ] `help` prints the list of commands
- [ ] `quit` prints a goodbye message and ends the program
- [ ] Anything else prints `I don't understand that.`
- [ ] Extra spaces and capital letters still work (`  QUIT ` quits)

**Hints:**
- Look up `std::io::stdin()` and `read_line`.
- `read_line` **adds** to a String rather than replacing what's there. Watch what happens on the second loop if you reuse the same String without clearing it.
- `print!` (without `ln`) may not show up before input is read. Look up `std::io::Write` and `flush()`.
- `trim()` and `to_lowercase()` are your friends.

📖 Book: [Ch 2 (Guessing Game)](https://doc.rust-lang.org/book/ch02-00-guessing-game-tutorial.html), [Ch 3](https://doc.rust-lang.org/book/ch03-00-common-programming-concepts.html)

---

## Milestone 2: Your crab

**Goal:** Ask for the crab's name at the start. Store the player's stats in a struct and show them with a `stats` command.

**You'll learn:** `struct`, `impl` blocks, associated functions (`new`) vs methods, `&self` vs `&mut self`, integer types.

**Done when:**
- [ ] A `Player` struct has a name, current HP, max HP, attack power and gold
- [ ] `Player::new(name)` builds a crab with starting stats
- [ ] `stats` prints them nicely
- [ ] A `take_damage` method lowers HP, and an `is_alive` method reports whether HP is above 0
- [ ] Taking more damage than your HP does **not** crash the program

**Hints:**
- If HP is a `u32` and you subtract too much, Rust panics in debug builds. Look up `saturating_sub`.
- Ask yourself: why does `take_damage` need `&mut self` while `is_alive` only needs `&self`?
- To test it, add a secret `hurt` command that deals 5 damage to yourself.

📖 Book: [Ch 5 (Structs)](https://doc.rust-lang.org/book/ch05-00-structs.html)

---

## Milestone 3: The cave

**Goal:** Build a small cave of 5 or 6 rooms by hand. The player can `look` and `go north/south/east/west`.

**You'll learn:** `enum`, `Vec`, `HashMap`, `Option`, `#[derive(...)]`.

**Done when:**
- [ ] A `Direction` enum has `North`, `South`, `East` and `West`
- [ ] A `Room` struct has a name, a description and its exits
- [ ] All rooms live in a `Vec<Room>`, and the game tracks which room you're in
- [ ] `look` shows the room and which exits it has
- [ ] `go north` moves you if there's an exit, or says `You can't go that way.`

**Hints:**
- An easy way to store exits is a `HashMap<Direction, usize>`, where the `usize` is the index of the other room in the `Vec`.
- To use your enum as a HashMap key, the compiler will ask you to derive some traits. Read the error and do what it says (`Debug`, `PartialEq`, `Eq`, `Hash`, `Clone`, `Copy`).
- `HashMap::get` returns an `Option`. Use `match` or `if let` on it.
- Sketch your cave map on paper first. It really helps.

📖 Book: [Ch 6 (Enums)](https://doc.rust-lang.org/book/ch06-00-enums.html), [Ch 8 (Collections)](https://doc.rust-lang.org/book/ch08-00-common-collections.html)

---

## Milestone 4: Commands as data, plus tests

**Goal:** Stop matching raw strings in the game loop. Turn the input into a `Command` enum first, then act on it.

**You'll learn:** enums that carry data, `Result`, exhaustive `match`, writing unit tests.

**Done when:**
- [ ] A `Command` enum has variants like `Go(Direction)`, `Look`, `Stats`, `Help` and `Quit`
- [ ] A function takes the input text and returns `Result<Command, String>`: `Ok(command)` when it understood, `Err(message)` when it didn't
- [ ] The game loop just matches on `Command`. Try removing one match arm and see how the compiler complains.
- [ ] Short forms work: `n` means go north, `l` means look
- [ ] At least 5 tests pass with `cargo test`, for example that `"go north"` parses to `Go(North)` and `"dance"` gives an error

**Hints:**
- `split_whitespace()` splits `"go north"` into words.
- Look up `#[cfg(test)]`, `#[test]` and `assert_eq!`.

📖 Book: [Ch 9 (Errors)](https://doc.rust-lang.org/book/ch09-00-error-handling.html), [Ch 11 (Tests)](https://doc.rust-lang.org/book/ch11-00-testing.html)

---

## Milestone 5: Monsters and combat

**Goal:** Some rooms contain a monster. You can't leave a room while its monster is alive. `attack` fights it, with random damage.

**You'll learn:** adding a library (crate), `Option<T>` inside structs, `&mut` borrowing, and your first real fight with the borrow checker.

**Done when:**
- [ ] You ran `cargo add rand` and checked what it changed in `Cargo.toml`
- [ ] A `Monster` struct has a name, HP and attack power
- [ ] `Room` has an `Option<Monster>`
- [ ] `attack` deals random damage to the monster, and then the monster hits back if it's still alive
- [ ] Defeating a monster removes it and gives you some gold
- [ ] If your HP reaches 0, it's game over

**Hints:**
- Look up `rand::random_range` (or `rand::rng().random_range(...)`) in the rand docs on [docs.rs/rand](https://docs.rs/rand).
- You'll probably hit "cannot borrow as mutable more than once" when you try to change the room's monster and the player at the same time. **This is the most important lesson in Rust.** Think about who owns what. Two ways out: keep the borrows short and separate, or temporarily *take* the monster out of the room (look up `Option::take`).

📖 Book: [Ch 4 (Ownership)](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html). Read this one properly; it's the heart of Rust.

---

## Milestone 6: Split into modules

**Goal:** `main.rs` is probably long by now. Move the code into the empty files that are already waiting.

**You'll learn:** `mod`, `pub`, `use`, `crate::`, privacy.

**Done when:**
- [ ] `Player` lives in `player.rs`, rooms and `Direction` in `world.rs`, `Command` and parsing in `command.rs`, and `Monster` in `monster.rs`
- [ ] `main.rs` mainly contains the game loop
- [ ] `cargo test` still passes, and so does `cargo clippy`

**Hints:**
- Adding `mod player;` in `main.rs` is what connects `player.rs`.
- Everything is private by default. The compiler will tell you what needs `pub`. Make public only what other files actually use.

📖 Book: [Ch 7 (Modules)](https://doc.rust-lang.org/book/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html)

---

## Milestone 7: Loot and inventory

**Goal:** Rooms contain items. You can `take` them, check your `inventory` and `use` them.

**You'll learn:** **moving** values between owners, the difference between moving and cloning, and searching and removing in a `Vec`.

**Done when:**
- [ ] An `Item` enum has a few kinds, such as a potion that heals a certain amount and a shell armour that raises max HP
- [ ] Rooms have a `Vec<Item>`, and so does the player
- [ ] `take potion` moves the item out of the room and into your inventory. Don't copy it: it should no longer be in the room.
- [ ] `inventory` lists what you carry
- [ ] `use potion` applies its effect and removes it from your inventory

**Hints:**
- `iter().position(...)` finds an index, and `Vec::remove(index)` hands you the item itself (ownership moves to you).
- Try to avoid `.clone()`. Moving the item is the point of this milestone.

---

## Milestone 8: Traits

**Goal:** Player and Monster both fight. Write the combat logic **once** so it works for both.

**You'll learn:** defining traits, implementing them, `impl Trait` arguments, and the `Display` trait.

**Done when:**
- [ ] A `Combatant` trait (or whatever you call it) has methods like `name`, `attack_power`, `take_damage` and `is_alive`
- [ ] Both `Player` and `Monster` implement it
- [ ] One function makes any combatant attack any other combatant, and your `attack` command uses it
- [ ] `Player`, `Monster` and `Item` implement `std::fmt::Display`, so `println!("{}", item)` works

📖 Book: [Ch 10 (Generics and Traits)](https://doc.rust-lang.org/book/ch10-00-generics.html)

---

## Milestone 9: Save and load

**Goal:** `save` writes the game to a file. At startup, if a save file exists, ask whether to continue.

**You'll learn:** `serde` (a library that turns your structs into JSON and back), derive macros, `std::fs`, and the `?` operator.

**Done when:**
- [ ] You ran `cargo add serde --features derive` and `cargo add serde_json`
- [ ] All your game-state types derive `Serialize` and `Deserialize`
- [ ] `save` writes something like `crab_save.json`. Open the file and look at it.
- [ ] Loading restores the same room, HP and inventory
- [ ] A missing or corrupted save file shows a friendly message instead of crashing
- [ ] Your save and load functions return `Result` and use `?` inside

**Hints:**
- Putting all game state in one `Game` struct (player, rooms, current room) makes saving a single line of serde code.
- Look up `Box<dyn std::error::Error>` as an easy return error type for now.

---

## Milestone 10: The boss and the ending

**Goal:** Make it a real game. Put **King Barnacle** in the deepest room. Defeat him to escape the cave and win.

**Done when:**
- [ ] The boss room is locked until you find the **Rusty Key** somewhere in the cave
- [ ] Defeating the boss prints a victory message with your final gold and the number of turns you took
- [ ] A friend can play from start to finish without the game crashing 🎉

---

## Stretch goals (pick any)

- **Colours:** red for damage, green for healing. Look at the `colored` crate.
- **Map command:** draw an ASCII map of the rooms you've visited.
- **Random caves:** generate the rooms and their contents with `rand`, so every game is different.
- **XP and levels:** gain stronger stats as you defeat monsters.
- **Shop:** a hermit crab trader who sells items for gold.
- **Critical hits and dodging:** add more randomness to combat.
- **Config file:** load room descriptions from a TOML or JSON file instead of hard-coding them.
- **Save slots:** let the player pick from several saves.

---

## Progress

- [ ] 0 Hello, crab
- [ ] 1 Game loop
- [ ] 2 Your crab
- [ ] 3 The cave
- [ ] 4 Commands and tests
- [ ] 5 Monsters and combat
- [ ] 6 Modules
- [ ] 7 Loot and inventory
- [ ] 8 Traits
- [ ] 9 Save and load
- [ ] 10 Boss and ending
