# Somnia – Mech Battle

Tap on enemies to shoot them — and don’t let the mechs reach you!  
Somnia – Mech Battle is a fast-paced arcade shooter where swarms of enemy robots charge at you. Blast them for points, chain combos, and survive as long as you can. Built for the Somnia Hackathon, the game blends classic action with Web3 rewards.

🎮 **Play now:** [https://thkien85.itch.io/somnia-mech-battle](https://thkien85.itch.io/somnia-mech-battle)  
📦 **Source:** [https://github.com/KelvinTrinhSG/Somnia-Mech-Battle](https://github.com/KelvinTrinhSG/Somnia-Mech-Battle)

---

## 🚀 Gameplay
- **Tap & Shoot** – Destroy incoming enemy mechs before they touch you.  
- **Combo & Survive** – Faster streaks = bigger score multipliers.  
- **Scaling Difficulty** – Enemies get quicker and tougher over time.  
- **3 Lives System** – You start each run with 3 lives. Each time a robot reaches you, you lose 1 life. Lose all 3 and it’s game over.

---

## 🌐 Web3 Features (Somnia)

### 1. **NFT Token Gate** – *The Token Gate NFT*
- **Type:** OpenEditionERC721  
- **Symbol:** `GATE`  
- **Description:** Your key to access exclusive content, features, or in-game areas. Acts as a digital pass for early access, special rewards, and gated events.  
- **Address:** `0x123151AbCd76d66564d6D19C82a20C0190e50cc9`  
- **Contract Link:** [View on Thirdweb](https://thirdweb.com/team/kelvincod/0e7eed2e2e708515a11d78eaedf37f02/contract/50312/0x123151AbCd76d66564d6D19C82a20C0190e50cc9)  
- **Claim Conditions:** Free  

---

### 2. **VIP NFT** – *The VIP NFT*
- **Type:** OpenEditionERC721  
- **Symbol:** `VIP`  
- **Description:** Grants elite supporters premium perks: early content access, VIP-only rewards, faster progression, and special in-game areas/events.  
- **Address:** `0x0D652f8bDBDD09f5555C16cEa45D6b8fA15623Cf`  
- **Contract Link:** [View on Thirdweb](https://thirdweb.com/team/kelvincod/0e7eed2e2e708515a11d78eaedf37f02/contract/50312/0x0D652f8bDBDD09f5555C16cEa45D6b8fA15623Cf)  
- **Claim Conditions:** Costs `0.1 STT`  

---

### 3. **GEM ERC20 Token** – *The GEM Token*
- **Type:** ERC20 Token Drop  
- **Symbol:** `GEM`  
- **Description:** Utility token rewarding player engagement. Earn GEMs through gameplay, feedback, and community contributions. Used to spin the Fortune Wheel for a chance to **double your score**.  
- **Address:** `0x76Fc5053b0405a9Bd49294bf2eF686A55A873f5c`  
- **Contract Link:** [View on Thirdweb](https://thirdweb.com/team/kelvincod/0e7eed2e2e708515a11d78eaedf37f02/contract/50312/0x76Fc5053b0405a9Bd49294bf2eF686A55A873f5c)  
- **Claim Conditions:** Costs `0.01 STT`  

---

## 🛠 How to Clone & Run Locally

### Prerequisites
- Unity 2022.3+ (LTS recommended)  
- Git  
- Thirdweb Unity SDK installed  
- Internet connection (for Web3 calls)

### 1) Clone
```bash
git clone https://github.com/KelvinTrinhSG/Somnia-Mech-Battle.git
cd Somnia-Mech-Battle
```

### 2) Open in Unity
- Open Unity Hub → Add project from disk → Select the cloned folder.  
- Let Unity import dependencies on first open.

### 3) Configure Web3
- Install Thirdweb Unity SDK (if not already).  
- In your Web3/Config script or ScriptableObject, set:  
  - **RPC:** Somnia (testnet/mainnet) endpoint  
  - **Contracts:**  
    - Token Gate NFT: `0x123151AbCd76d66564d6D19C82a20C0190e50cc9`  
    - VIP NFT: `0x0D652f8bDBDD09f5555C16cEa45D6b8fA15623Cf`  
    - GEM ERC20: `0x76Fc5053b0405a9Bd49294bf2eF686A55A873f5c`  
- Connect a wallet for on-chain actions (claim/spin/redeem).

### 4) Run / Build
- In Editor: Press **Play**.  
- WebGL: `File → Build Settings → WebGL → Build and Run` (then deploy to Itch.io or your host).

---

## 🧩 Tech Stack
- Unity (C#)  
- Thirdweb Unity SDK (NFT/ERC20, claims, spins, redemptions)  
- Somnia blockchain (STT token)  

---

## 🤝 Contributing
Pull requests are welcome!  
- Fork the repo  
- Create a feature branch `feat/your-feature`  
- Open a PR with a clear description

---

## 📜 License
MIT — use, remix, and build on it. Please credit the project.
