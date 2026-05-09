# Bug-Report-Project

# OrangeHRM Bug Report — QA Testing Project

## Project Overview
Manual testing project performed on the OrangeHRM Demo application.
Identified and documented 12 bugs across security, access control,
validation, and usability areas.

## Application Under Test
- **App:** OrangeHRM (Open Source Demo)
- **URL:** https://opensource-demo.orangehrmlive.com
- **Browser:** Chrome 136 | **OS:** Windows 10/11

## Bug Summary

| Bug ID | Title | Priority | Severity |
|--------|-------|----------|----------|
| B_001 | Add Employee form allows saving with empty fields | High | High |
| B_002 | Non-admin can add Membership without permission | High | High |
| B_003 | Non-admin can delete Membership without permission | High | Critical |
| B_004 | Session does not expire after browser tab close | Medium | Medium |
| B_005 | System allows duplicate employee names | Medium | Medium |
| B_006 | Name fields accept numeric values | Medium | Medium |
| B_007 | No proper validation on Driving License details | Medium | Medium |
| B_008 | Membership Name accepts special characters | Medium | Medium |
| B_009 | Language field accepts numeric values | Medium | Medium |
| B_010 | Skill option accepts empty Description field | Medium | Medium |
| B_011 | No Show/Hide toggle on password field | Low | Low |
| B_012 | Inconsistent validation messages across app | Low | Low |

## Types of Bugs Found
- 🔴 Security & Access Control (B_002, B_003, B_004)
- 🟠 Form Validation (B_001, B_005, B_006, B_007, B_008, B_009, B_010)
- 🟡 UI/UX (B_011, B_012)

## Tools Used
- Manual Testing
- MS Excel (Bug Tracking)
- Chrome DevTools
- OrangeHRM Demo Environment
