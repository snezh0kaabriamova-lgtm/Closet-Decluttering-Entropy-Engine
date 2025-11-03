## Overview

This PR introduces two blockchain-based organizational contracts for the Closet-Decluttering-Entropy-Engine: the Hanger Geometry Optimizer and the Mystery Cable Classifier. These contracts bring mathematical precision and permanent record-keeping to the age-old problems of closet organization.

## What's New

### Hanger Geometry Optimizer Contract

A sophisticated smart contract that maintains perfect 120-degree spacing between hangers. Key features include:

- **Hanger Registration System**: Register hangers with unique IDs and positions (0-359 degrees)
- **Spacing Calculation**: Calculate angular distance between any two hangers
- **Optimization Tracking**: Automated hourly optimization checks with historical records
- **Position Management**: Update hanger positions and track adjustment history
- **Compliance Monitoring**: 5-degree tolerance for optimal spacing validation

**Public Functions:**
- `register-hanger`: Add new hangers to the system
- `update-hanger-position`: Adjust hanger positions
- `calculate-spacing`: Determine spacing between hangers
- `optimize-hangers`: Run optimization checks
- `deactivate-hanger`: Remove hangers from active tracking

**Read-Only Functions:**
- `get-hanger-info`: Retrieve hanger details
- `get-spacing-info`: Get spacing compliance data
- `get-optimization-report`: View optimization history
- `get-total-hangers`: Count active hangers
- `get-total-optimizations`: Track optimization runs

### Mystery Cable Classifier Contract

An intelligent cable management system that applies ML-inspired logic to categorize cables. The system defaults to the wisdom of "keep, might need someday." Key features include:

- **Cable Registration**: Register cables with names and descriptions
- **Automatic Classification**: Smart categorization system with default recommendations
- **Category Management**: Four classification levels (keep, might-need, probably-important, definitely-needed)
- **Historical Tracking**: Complete audit trail of all classification decisions
- **Tagging System**: Add custom tags to cables for better organization
- **User Ownership**: Each user maintains their own cable collection

**Public Functions:**
- `register-cable`: Add new cables to the system
- `classify-cable`: Get classification recommendations
- `update-cable-category`: Manually override classification
- `add-cable-tag`: Tag cables with custom labels
- `remove-cable`: Delete cables from tracking
- `update-cable-description`: Modify cable descriptions

**Read-Only Functions:**
- `get-cable-info`: Retrieve cable details
- `get-classification-history`: View classification timeline
- `get-total-cables`: Count registered cables
- `get-total-classifications`: Track classification operations
- `has-cable-tag`: Check for specific tags
- `get-recommendation`: Get classification advice
- `get-category-info`: View category metadata

## Technical Implementation

Both contracts are implemented in Clarity with the following characteristics:

- **No External Dependencies**: Fully self-contained with no cross-contract calls or trait usage
- **Ownership Model**: User-owned resources with permission checks
- **Error Handling**: Comprehensive error codes for all failure scenarios
- **Gas Optimization**: Efficient data structures and minimal storage operations
- **Type Safety**: Strong typing throughout with proper data validation

## Data Structures

### Hanger Geometry Optimizer
- Maps for hanger storage, spacing records, and optimization history
- Configurable optimization intervals (default: 1 hour)
- Support for up to 1,000 hangers

### Mystery Cable Classifier
- Maps for cable storage, categories, classification history, and tags
- Support for up to 10,000 cables
- Flexible category system with admin configuration

## Code Quality

- ✅ All contracts pass `clarinet check` validation
- ✅ Clean Clarity syntax with proper formatting
- ✅ Comprehensive function documentation
- ✅ Both contracts exceed 150 lines of implementation
- ✅ Logical separation of public and read-only functions

## Testing

Test scaffolding has been generated for both contracts:
- `tests/hanger-geometry-optimizer.test.ts`
- `tests/mystery-cable-classifier.test.ts`

## Why This Matters

These contracts demonstrate:
- **Blockchain for Organization**: Permanent, immutable record-keeping for organizational decisions
- **Smart Contract Design**: Proper separation of concerns and access control
- **Practical Clarity**: Real-world application of Clarity smart contracts
- **Scalable Architecture**: Support for multiple users with isolated data

## Next Steps

1. Implement comprehensive test suites
2. Add event emissions for better transaction tracking
3. Consider adding batch operations for efficiency
4. Explore integration with storage systems for images/metadata

---

**Deployment Target:** Stacks Blockchain  
**Language:** Clarity  
**Framework:** Clarinet  
**Status:** Ready for Review
