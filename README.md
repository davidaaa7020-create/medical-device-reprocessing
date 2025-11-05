# Medical Device Reprocessing

A Clarity smart contract for tracking medical device sterilization workflows from collection through certification. This system enables reprocessing facilities to maintain comprehensive records of device handling, cleaning protocols, quality inspections, and inventory management on-chain.

## What This Does

The contract tracks four critical stages: device registration upon collection with manufacturer and serial number details, cleaning protocol execution with technician assignments and solution tracking, quality assurance inspections with pass/fail certification, and real-time inventory updates including sterilization expiry dates. Device status automatically updates as it progresses through each stage.

## Technical Implementation

Built using Clarity maps with separate nonces for devices, protocols, QA records, and inventory entries. Authorization checks ensure only assigned technicians can complete their protocols. The quality check function dynamically sets device status based on inspection results, either "certified" or "failed". All timestamps use burn-block-height for consistent on-chain time tracking.
