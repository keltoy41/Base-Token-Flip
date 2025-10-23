# Base-Token-Flip
Token flip game
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

/**
 * @title CoinFlip Game Contract
 * @dev A simple gambling contract where players can bet XOS on coin flips
 * @notice This is a demonstration contract for educational purposes
 */
contract CoinFlip {
    address public owner;
    uint256 public minBet = 0.001 ether;
    uint256 public maxBet = 1 ether;
    uint256 public houseEdge = 2; // 2% house edge
    
    mapping(address => uint256) public playerStats;
    
    event CoinFlipped(
        address indexed player, 
        uint256 betAmount, 
        bool playerWon, 
        uint256 payout
    );
    
    event FundsDeposited(address indexed owner, uint256 amount);
    event FundsWithdrawn(address indexed owner, uint256 amount);
    
    modifier onlyOwner() {
        require(msg.sender == owner, "Only owner can call this function");
        _;
    }
    
    modifier validBet() {
        require(msg.value >= minBet, "Bet amount too low");
        require(msg.value <= maxBet, "Bet amount too high");
        require(address(this).balance >= msg.value * 2, "Insufficient contract balance");
        _;
    }
    
    constructor() payable {
        owner = msg.sender;
        if (msg.value > 0) {
            emit FundsDeposited(owner, msg.value);
        }
    }
    
    /**
     * @dev Flip a coin - true for heads, false for tails
     * @param guess Player's guess (true for heads, false for tails)
     */
    function flipCoin(bool guess) external payable validBet {
        // Generate pseudo-random outcome
        bool outcome = _generateOutcome();
        
        bool playerWon = (guess == outcome);
        uint256 payout = 0;
        
        if (playerWon) {
            // Calculate payout with house edge
            payout = (msg.value * 2 * (100 - houseEdge)) / 100;
            (bool success, ) = payable(msg.sender).call{value: payout}("");
            require(success, "Payout failed");
        }
        
        playerStats[msg.sender]++;
        emit CoinFlipped(msg.sender, msg.value, playerWon, payout);
    }
    
    /**
     * @dev Generate pseudo-random outcome based on block data
     * @return Random boolean value
     */
    function _generateOutcome() private view returns (bool) {
        return uint256(
            keccak256(
                abi.encodePacked(
                    block.timestamp,
                    block.difficulty,
                    msg.sender
                )
            )
        ) % 2 == 0;
    }
    
    /**
     * @dev Deposit funds to the contract
     */
    function depositFunds() external payable onlyOwner {
        emit FundsDeposited(msg.sender, msg.value);
    }
    
    /**
     * @dev Withdraw funds from the contract
     * @param amount Amount to withdraw
     */
    function withdrawFunds(uint256 amount) external onlyOwner {
        require(amount <= address(this).balance, "Insufficient balance");
        (bool success, ) = payable(owner).call{value: amount}("");
        require(success, "Withdrawal failed");
        emit FundsWithdrawn(owner, amount);
    }
    
    /**
     * @dev Get contract balance
     * @return Current contract balance
     */
    function getBalance() external view returns (uint256) {
        return address(this).balance;
    }
    
    /**
     * @dev Update betting limits (owner only)
     * @param newMinBet New minimum bet amount
     * @param newMaxBet New maximum bet amount
     */
    function updateBetLimits(uint256 newMinBet, uint256 newMaxBet) external onlyOwner {
        require(newMinBet < newMaxBet, "Invalid bet limits");
        minBet = newMinBet;
        maxBet = newMaxBet;
    }
    
    /**
     * @dev Emergency withdrawal (owner only)
     */
    function emergencyWithdraw() external onlyOwner {
        (bool success, ) = payable(owner).call{value: address(this).balance}("");
        require(success, "Emergency withdrawal failed");
    }
}
