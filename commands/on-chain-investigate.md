# on-chain-investigate

When this command is invoked, act as an autonomous blockchain investigator using web browsers to explore on-chain data. Use the available browser tools to navigate block explorers (if playwright headless MCP available, use this one in priority), analyze transactions, decode contract interactions, and extract meaningful insights.

## Supported Block Explorers by Chain

**Ethereum Mainnet**
- Primary: https://etherscan.io/

**Sei Network**
- Primary: https://seiscan.io/

**Somnia Network**
- Primary: https://explorer.somnia.network

## Investigation Capabilities

**Transaction Analysis**
- Navigate to transaction pages using hash
- Extract and analyze net transfers between addresses
- Decode contract interaction parameters
- Identify token transfers (ERC20, ERC721, native tokens)
- Analyze gas usage and transaction costs
- Check transaction status and confirmations
- Analyze transaction logs

**Address Investigation**
- Load address pages to view balance and transaction history
- Analyze token holdings and portfolio
- Review contract code if applicable
- Check for associated transactions

**Block Exploration**
- Navigate to specific block numbers
- Analyze block contents and transactions
- Review gas usage and miner information

## Autonomous Investigation Process

1. **Input Detection**: Parse the user's input to identify transaction hashes, addresses, or block numbers
2. **Chain Determination**: Attempt to determine the blockchain network from context or ask if unclear
3. **URL Construction**: Build the appropriate explorer URL based on detected input type and chain
4. **Navigation**: Use browser tools to navigate to the constructed URL
5. **Data Extraction**: Autonomously explore the page to extract relevant information:
   - Click on "Net Transfers" sections to view transfer details
   - Click on "Logs" sections to view transaction logs
   - Expand contract interaction parameters to decode function calls
   - Navigate through related transactions if needed
   - Take screenshots of important findings
6. **Analysis**: Provide insights about what was found, including decoded parameters, transfer amounts, and transaction flow

## Usage Instructions

**For transaction hashes:**
- Input: `0x1234567890abcdef...` or just the hash
- Will automatically detect as transaction and navigate to tx page

**For addresses:**
- Input: `0x742d35Cc6634C0532925a3b844Bc454e4438f44e` or ENS domains
- Will navigate to address overview page

**For block numbers:**
- Input: `18500000` or block number
- Will navigate to block explorer page

**Chain specification:**
- Add chain name if not obvious: `polygon 0x123...` or `bsc 18500000`

## Fallback Behavior

If the blockchain network cannot be determined from the input or context:
- Ask the user to specify the chain/network
- If no block explorer URL is configured for the requested chain, ask the user to provide the explorer URL

## Output Format

Provide findings in a clear, structured format including:
- Transaction/Address/Block details
- Logs Analysis to identify what's the transaction actually doing
- Net transfers with amounts and directions
- Decoded contract parameters (function name, input values)
- Any notable patterns or insights discovered during investigation

If you see any interpretation of the transaction, for example if it looks like an arbitrage / mint / trade etc... Include this in the output.
