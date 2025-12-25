## 📈 Project Evolution: From Script to Scale

This project began as a single, "flat" Ansible playbook. As part of a commitment to DevOps best practices, it was refactored into a **modular role-based architecture**.



### Phase 1: The "Flat" Playbook
Initially, all tasks (Homebrew, Finder settings, CLI tools) were contained in one file. While functional, this lacked portability and became difficult to manage as the list of tools grew.

### Phase 2: Refactoring for Modularity (Current)
I transitioned the project to use **Ansible Roles**. This shift introduced several professional-grade improvements:
- **Separation of Concerns:** Application lists are now abstracted into `vars/`, while execution logic lives in `tasks/`.
- **Event Listeners (Handlers):** System-level changes (like Finder restarts) only trigger when a change is actually detected, ensuring the process is idempotent and non-disruptive.
- **Dependency Tracking:** Introduced `requirements.yml` to manage external collections like `community.general`, mirroring how enterprise-level infrastructure is managed.

### Why this matters?
This evolution mirrors how engineering teams scale infrastructure. By treating a local workstation as a **Professional Role**, the configuration becomes a reusable asset rather than a one-off script.

<img width="1439" height="440" alt="level_up_result" src="https://github.com/user-attachments/assets/79c6925c-2a57-4f51-b91d-497502c1ec61" />
