Spatial distributions are ways to extract recent changes or the state from blockchain data by representing it as an image. The following sections assume that you are familiar with the distributions defined in [the paper](https://github.com/Zvezdin/blockchain-predictor/blob/master/paper/paper.pdf).

# Additional distributions
Distributions, not defined in the paper but that have been implemented and experimented with.

## Contract balance last seen distribution
Distribution of contract accounts based on their balance (X) and seconds since last activity (Y).

_An example distribution with Log 1.2 scale:_

![An example distribution with Log 1.2 scale](https://github.com/Zvezdin/blockchain-predictor/blob/master/materials/distributions/contractBalanceLastSeenDistribution_log1_2.png)

_An example distribution with Log 2 scale:_

![An example distribution with Log 2 scale](https://github.com/Zvezdin/blockchain-predictor/blob/master/materials/distributions/contractBalanceLastSeenDistribution_log2.png)

## Contract volume in ERC20 Distribution
Distribution of **recently active** contract accounts based on input volume (X) and number of (ERC20) operations with them (Y).

_An example distribution with Log 2 scale:_

![An example distribution with Log 2 scale](https://github.com/Zvezdin/blockchain-predictor/blob/master/materials/distributions/contractVolumeInERC20Distribution_log2_v2_stateless.png)