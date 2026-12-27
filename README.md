# Limiting Admin Access with Administrative Units in Microsoft Entra ID

A lab project that gives a regional admin control over one branch instead of the whole company, and lets a team lead manage their own group without an admin role.

Built by Divine Oguamanam.

> This is a simulation in a test tenant. The employees are made up.

## The problem

In a growing company, a regional admin often gets access to everything. If that account is stolen or misused, the whole company is at risk.

This lab gives each person only the access they need:

| Person | Job | Access |
|---|---|---|
| Bob Jones | Regional admin for New York | An admin role that works only inside the New York unit |
| Greg Johnson | Marketing lead | Owner of one group, with no admin role |

## How it works

```mermaid
flowchart TD
    subgraph NY[NY-Administrative-Unit]
        S[NY-Staff-Group, security group]
        M[NY-Marketing-Group, Microsoft 365 group]
    end
    B[Bob Jones, admin role for this unit] --> S
    G[Greg Johnson, group owner] --> M
```

## Tools

- Microsoft Entra ID P2 (test tenant)
- Administrative Units
- Role-based access control (RBAC)
- Privileged Identity Management (PIM), to assign the role
- Security groups and Microsoft 365 groups
- Microsoft Authenticator, for Bob's sign-in

## 1. Find and remove too much access

I created Bob's account and gave him the **Hybrid Identity Administrator** role. When I checked the result, the scope was **Directory**. This means the role covered the whole company.

![Bob's role covers the whole directory](Images/step%2011.jpg)

I removed the role, so Bob was a normal user again.

## 2. Create the New York unit

An Administrative Unit is a container for the users, groups and devices of one part of a company. I created `NY-Administrative-Unit`.

![Creating the unit](Images/step%2015.jpg)

I left **Restricted management** off, so the central IT team can still help with everything inside the unit.

## 3. Give Bob the role again, for New York only

This time I assigned the role from inside the unit. The scope now shows `NY-Administrative-Unit` instead of **Directory**.

![Bob's role covers only the New York unit](Images/step%2026.jpg)

I chose an **active** assignment, so the role is always on. This was simpler for the lab. In a real company, an **eligible** assignment is safer, because the admin turns the role on only when needed.

## 4. Create the groups

| Group | Type | Who manages it |
|---|---|---|
| `NY-Staff-Group` | Security | Bob, through his role in the unit |
| `NY-Marketing-Group` | Microsoft 365 | Greg, as an owner of the group |

I added five employees to the staff group, then placed the group in the New York unit.

![Creating the staff group](Images/step%2029.jpg)

![Members of the staff group](Images/step%2033.jpg)

I created the marketing group inside the unit, with three members and Greg as an owner.

![Both groups inside the unit](Images/step%2037.jpg)

## 5. Test the limits

I signed in as each person in a private browser window and tried to add a member to both groups.

### Bob and the staff group: allowed

Bob found Bruno Capson and added him. The group went from five members to six.

![Bob adds a member](Images/step%2050.jpg)

![Six members in the staff group](Images/step%2051.jpg)

### Bob and the marketing group: blocked

The **Add members** button was greyed out, although the group is in Bob's unit.

![Bob cannot change the marketing group](Images/step%2052.jpg)

### Greg and the marketing group: allowed

Greg added Sarah Lee. He could do this because he owns the group.

![Greg adds a member](Images/step%2056.jpg)

![Sarah Lee in the marketing group](Images/step%2057%20.jpg)

### Greg and the staff group: blocked

The **Add members** button was greyed out, because Greg does not own this group and has no admin role.

![Greg cannot change the staff group](Images/step%2058.jpg)

### Results

| Person | Group | Expected | Result |
|---|---|---|---|
| Bob | `NY-Staff-Group` | Allowed | Passed |
| Bob | `NY-Marketing-Group` | Blocked | Passed |
| Greg | `NY-Marketing-Group` | Allowed | Passed |
| Greg | `NY-Staff-Group` | Blocked | Passed |

## Security ideas used

- **Least privilege:** each person gets only the access their job needs.
- **Limited scope:** the same role is much less dangerous when it covers one unit.
- **Delegation:** a team lead can manage their own group without an admin role.
- **Testing:** I checked what people cannot do, as well as what they can.

## Limits

- Bob can change who is in the staff group. He does not automatically control the accounts of its members, because those accounts are not in the unit themselves.
- I tested group membership only. I did not test password resets, account changes or groups outside the unit.
- The Hybrid Identity Administrator role is made mainly for directory sync. A role such as Groups Administrator would fit this job better.
- Bob's role is always on.
- I built everything by hand in the portal.

## Next steps

- Compare the result with the Groups Administrator and User Administrator roles
- Use eligible assignments, so Bob turns the role on only when needed
- Add the New York accounts to the unit and test what Bob can change
- Test a group outside the unit
- Build the setup with PowerShell

## What I learned

- Always check the scope of a role, as well as its name. Bob's first role covered the whole company.
- Putting a group in a unit does not put its members in that unit.
- Owning a group can be enough. Not every task needs an admin role.

All 58 screenshots are in the [`Images`](Images) folder.

## Related projects

- [Secure onboarding and device grouping](https://github.com/Divsupport/Azure-EntraID-ZeroTrust-Automation): creating accounts with PowerShell and protecting sensitive labels.
- [Identity lifecycle automation](https://github.com/Divsupport/Enterprise-Identity-Lifecycle-Automation-Joiner-Mover-Leaver-Pipeline-): automating what happens when people join, move or leave.

## Contact

- LinkedIn: [divine-oguamanam](https://linkedin.com/in/divine-oguamanam-a21765337)
- X: [@syskko](https://twitter.com/syskko)
