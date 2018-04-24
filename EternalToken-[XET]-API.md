# API Index
Api's server address: https://api.atom-solutions.net/, method GET.
Each request should have a mandatory apiKey parameter.

## Methods

* [getTokenInfo](#get-token-info)
* [getAddressInfo](#get-address-info)
* [getTxInfo](#get-transaction-info)
* [getTokenHistory](#get-last-token-operations)
* [getAddressHistory](#get-last-address-operations)
* [getAddressTransactions](#get-address-transactions)

## Errors

* [Error response](#error-response)

***

### Get token info

**Request**

    /getTokenInfo/{address}

**Response**

    {
        address:        # token address,
        totalSupply:    # total token supply,
        name:           # token name,
        symbol:         # token symbol,
        decimals:       # number of significant digits,
        price: {        # token price (false, if not available)
            rate:       # current rate
            currency:   # token price currency (USD)
            diff:       # 24 hour rate difference (in percent)
            ts:         # last rate update timestamp
        },
        owner:          # token owner address,
        countOps:       # total count of token operations
        totalIn:        # total amount of incoming tokens
        totalOut:       # total amount of outgoing tokens
        holdersCount:   # total numnber of token holders
        issuancesCount: # total count of token issuances
    }

**Examples**

Request:

    /getTokenInfo/0xff71cb760666ab06aa73f34995b42dd4b85ea07b?apiKey=freekey
Response:

    {
        address:        "0x48c80f1f4d53d5951e5d5438b54cba84f29f32a5",
        totalSupply:    "11000000000000000000000000",
        name:           "ETERNAL TOKEN",
        symbol:         "XET",
        decimals:       "8",
        price: {
            rate:       # price,
            currency:   # currency symbol,
            diff:       # difference,
            ts:         # timestamp
        },
        owner:          # owner,
        countOps:       # countOps
        totalIn:        # totalIn
        totalOut:       # totalOut
        holdersCount:   # holdersCount
        issuancesCount: # issuancesCount
    }
***

### Get address info

**Request**

    /getAddressInfo/{address}

**Response**

    {
        address: # address,
        ETH: {   # ETH specific information
            balance:  # ETH balance
            totalIn:  # Total incoming ETH value
            totalOut: # Total outgoing ETH value
        },
        contractInfo: {  # exists if specified address is a contract
           creatorAddress:  # contract creator address,
           transactionHash: # contract creation transaction hash,
           timestamp:       # contract creation timestamp
        },
        tokenInfo:  # exists if specified address is a token contract address (same format as token info),
        tokens: [   # exists if specified address has any token balances
            {
                tokenInfo: # token data (same format as token info),
                balance:   # token balance (as is, not reduced to a floating point value),
                totalIn:   # total incoming token value
                totalOut:  # total outgoing token value
            },
            ...
        ],
        countTxs:    # Total count of incoming and outcoming transactions (including creation one),
    }

**Examples**

Request:

    /getAddressInfo/0xff71cb760666ab06aa73f34995b42dd4b85ea07b

***

### Get transaction info

**Request**

    /getTxInfo/{transaction hash}

***Response***

    {
        hash:          # transaction hash,
        timestamp:     # transaction block time,
        blockNumber:   # transaction block number,
        confirmations: # number of confirmations,
        success:       # true if there were no errors during tx execution
        from:          # source address,
        to:            # destination address,
        value:         # ETH send value,
        input:         # transaction input data (hex),
        gasLimit:      # gas limit set to this transaction,
        gasUsed:       # gas used for this transaction,
        logs: [        # event logs
            {
                address: # log record address
                topics:  # log record topics
                data:    # log record data
            },
            ...
        ],
        operations: [  # token operations list for this transaction
            {
                # Same format as /getTokenHistory
            },
            ...
        ]
    }

**Examples**

Request:

    /getTxInfo/0x6aa670c983425eba23314459c48ae89b3b8d0e1089397c56400ce2da5ece9d26
***

### Get last token operations

**Request**

    /getTokenHistory/[address]

**Response**

    {
        operations: [
            {
                timestamp:       # operation timestamp
                transactionHash: # transaction hash
                tokenInfo:       # token data (same format as token info),
                type:            # operation type (transfer, approve, issuance, mint, burn, etc),
                address:         # operation target address (if one),
                from:            # source address (if two addresses involved),
                to:              # destination address (if two addresses involved),
                value:           # operation value (as is, not reduced to a floating point value),
            },
            ...
        ]
    }
**Examples**
***

### Get last address operations

**Request**

    /getAddressHistory/{address}

**Response**

    {
        operations: [
            {
                timestamp:       # operation timestamp
                transactionHash: # transaction hash
                tokenInfo:       # token data (same format as token info),
                type:            # operation type (transfer, approve, issuance, mint, burn, etc),
                address:         # operation target address (if one),
                from:            # source address (if two addresses involved),
                to:              # destination address (if two addresses involved),
                value:           # operation value (as is, not reduced to a floating point value),
            },
            ...
        ]
    }
**Examples**

Show last MKR token transfers for address 0x1f5006dff7e123d550abc8a4c46792518401fcaf:

    /getAddressHistory/0x1f5006dff7e123d550abc8a4c46792518401fcaf?apiKey=freekey&token=0xc66ea802717bfb9833400264dd12c2bceaa34a6d&type=transfer
***

### Get address transactions

Returns list of address transactions.

**Request**

    /getAddressTransactions/{address}

**Response**

    [
        {
            timestamp:       # operation timestamp
            from:            # source address (if two addresses involved),
            to:              # destination address (if two addresses involved),
            hash:            # transaction hash
            value:           # ETH value (as is, not reduced to a floating point value),
            input:           # input data
            success:         # true if transactions was completed, false if failed
        },
    ]
**Examples**

    /getAddressTransactions/0xb297cacf0f91c86dd9d2fb47c6d12783121ab780?apiKey=freekey
***

### Error response
    {
        error: {
            code:    # error code (integer),
            message: # error message
        }
    }
