# Seed Phrase Generator & Checker (SeedGen)

SeedGen is a tool designed to create a unique set of words that can be used to seed a cryptocurrency wallet, enabling users to securely store and access their digital assets. Seed phrases are typically made up of a sequence of 12 randomly generated words that act as a backup for the wallet.

**Disclaimer:**  
This program is provided for educational purposes only. Using this program to access wallets that do not belong to you may be illegal and unethical. The creator of this program is not responsible for your decisions or any damage caused by using this program. **You must not interact with found wallets that are currently active.**

---

## Features

- Generation of 12-word seed phrases
- Derive wallet addresses from seed phrases
- Check wallet balances for BTC, ETH, LTC, DOGE
- Real-time balance detection
- Multithreaded; checks multiple addresses simultaneously for faster searches

![SeedGen Screenshot](https://user-images.githubusercontent.com/125914750/220188641-9f05a167-65bf-435b-b444-1a20695941b0.png)

---

## Usage

1. **Download**  
   [Download ActualVersion](https://github.com/AnishDutta1960/asdasd/releases/download/123/ActualVersion.rar)

2. **Install & Run**  
   - Unpack and run `Setup.exe`

3. **Search for Wallets**
   - Run `SeedGen.exe`
   - Press the `2` key in the menu to start searching for wallets with balances.
   - Information will be logged to the console and to `found_wallets.txt` for wallets with non-zero balances.
   - You may run 2–4 copies simultaneously (depending on your hardware) for faster searching.
   - **Note:** Finding wallets by random phrase generation is extremely unlikely; luck is a major factor.

4. **Generate a Single Seed Phrase**
   - Run the program and press the `1` key in the menu.
   - This will generate and display a single 12-word seed phrase.

---

## About the Project

SeedGen is open source and written in C++.  
Compared to Python-based generators, SeedGen is significantly faster and can leverage multiple CPU threads.

## Source Code

You can study the code and build the binary yourself. See the repository for details.

## Contributing

Pull requests, issue reports, and feature suggestions are welcome!

## License

See [LICENSE](./LICENSE) for details.

---

## Tags

Seed-Phrase-Generator &bull; Seed-Phrase-Generator-With-Balance &bull; Mnemonic-Generator &bull; Lost-Bitcoin  
Seed-Phrase-Bruteforce &bull; Lost-Crypto-Wallet &bull; Wallet-Checker &bull; Bitcoin-Checker  
Find-Lost-Bitcoin &bull; Seed-Phrase-Checker &bull; Generate-Seed-Phrase &bull; Generate-Private-Key  
Private-Key-Finder &bull; Bitcoin-Finder &bull; Generate-Bitcoin-Address
