# Welcome to the WalletWave wiki!

## About WalletWave
**WalletWave** is a Python-based tool for analyzing Solana wallet transactions. Designed for copy-traders or crypto enthusiasts who want to get an edge into the meme token market. WalletWave offers features like:

- **Transaction Analysis:** View Profit and Loss (PNL), trades, and balances
- **GMGN Risk Analysis:** GMGN.ai risk statistics are shown along with the wallet performance data. 
- **Custom Plugins:** Extend the functionality with custom modular plugins
- **Export Options:** Export data to CSV or TXT for further analysis
- **Cross-Platform:** Works with any operating system that has Python 3.8 or higher installed

Whether you are looking to track wallet performance, be a plugin developer, collaborator, or integrate WalletWave into your workflow, this Wiki will help you get started. 

## Getting Started  
    Installation  
    - Learn how to install WalletWave on your system:
        #### Prerequisites
        - **[Python 3.8+](https://www.python.org/)**
        - **[pip](https://pip.pypa.io/en/stable/installation/)**
        - **[Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)** (to clone repo)
        - **Build Tools** (`pip install build`)

    ### Windows Installation

    #### Option 1: Using `make`
    - Install `make` via [Chocolatey](https://chocolatey.org/) or [GnuWin32](http://gnuwin32.sourceforge.net/).
    - Clone the repository or download from [Releases](https://github.com/LetsStartWithPurple/WalletWave/releases)
      ```bash
      git clone  https://github.com/LetsStartWithPurple/WalletWave.git
      ``` 
    - Change Directory
       ```bash
       cd WalletWave 
       ```
    - Install with make
      ```bash
      make install
      ```
    - Activate virtual environment  
        **Powershell**  ```.venv\Scripts\Activate.ps1```  
        **Command Prompt** ```.venv\Scripts\activate.bat```  

    - Run WalletWave
      ```bash 
      walletwave 
      ```
    #### Option 2: Manual Installation (no make)  
    - Clone the repository or download from [Releases](https://github.com/LetsStartWithPurple/WalletWave/releases)

    - Navigate to project directory

    - Create virtual environment
      ```bash
      python3 -m venv .venv
      ```

    - Activate virtual environment  
        **Powershell**  ```.venv\Scripts\Activate.ps1```  
        **Command Prompt** ```.venv\Scripts\activate.bat```

    - Install dependencies:
      ```bash
      pip install --upgrade pip
      ```
      ```bash
      pip install .
      ```

    - Run WalletWave:
      ```bash
      walletwave 
      ```

    ### Linux Installation

2. **Configuration**   
- Customize WalletWave to fit your needs:
    - [Program Configurations](https://github.com/LetsStartWithPurple/WalletWave/wiki/Program-Configurations)

3. **Using WalletWave**  
- Understand how to use WalletWave's features:

4. **Plugin Development**  
- Learn how to extend WalletWave by making your own plugins!
    - [Plugin Development](https://github.com/LetsStartWithPurple/WalletWave/wiki/2.-Plugin-Development)

---
## Community and Support  
Join the WalletWave community to share ideas, ask questions, or contribute:
- [GitHub Discussions](https://github.com/LetsStartWithPurple/WalletWave/discussions)
- [Report Issues](https://github.com/LetsStartWithPurple/WalletWave/issues)
- Discord (Coming Soon)

## Contributing  
We welcome contributions! If you'd like to help improve WalletWave, please see:
- [Contributing Guidelines](https://github.com/LetsStartWithPurple/WalletWave/blob/main/CONTRIBUTING.md)
- [Code of Conduct](https://github.com/LetsStartWithPurple/WalletWave/blob/main/CODE_OF_CONDUCT.md)

## Disclaimer  
**WalletWave** is for educational and informational purposes only. Please do your own research and use additional tools for analysis before making any financial decisions. 

