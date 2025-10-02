Author: Egwu Peter Environment: Manage-Access-Controls-in-Linux-Machine

# Access Control in Linux Machine

## Project Overview
This project demonstrates access control mechanisms in a Linux environment, focusing on user management, group creation, permission assignment, and verification. It uses a step-by-step approach to create test users, groups, directories, and files, then configures and tests permissions. The tutorial is based on a sequence of actions captured in screenshots, which are linked below for visual reference.

**Prerequisites:**
- A Linux distribution (e.g., Ubuntu) with terminal access.
- Root or sudo privileges.
- Basic familiarity with command-line operations.

**Objectives:**
- Create and manage users and groups.
- Assign and modify file/directory permissions.
- Verify changes and test access controls.


1 **First you click on the terminal icon**  
   ![](./img/01.first_you_click_on_the_terminal_icon.png)  
   Launch the terminal application to begin executing commands.

2 **Type sudo su and press Enter to run programs as the root user**  
   ![](./img/02.type_sudo_su_and_press_Enter_to_run_programs_as_the_root_user.png)
   Enter `sudo su` to switch to the root user for administrative privileges. Provide your password when prompted.

3 **Type user add test user01**  
   ![](./img/03.type_user_add_test_user01.png)
   Run `useradd testuser01` to create a new user account named testuser01.

4 **Type passwdtestuser01 to set password for the new user**  
   ![](./img/04.type_passwdtestuser01_to_set_password_for_the_new_user.png) 
   Execute `passwd testuser01` to set a password for the new user. Enter and confirm the password.

5 **Password successfuly updated**  
  ![](./img/05.password_successfuly_updated.png)   
   Confirmation message appears indicating the password for testuser01 has been updated successfully.

6 **Create another user successfully**  
   ![](./img/06.create_another_user_successfully.png)  
   Repeat the process: `useradd testuser02` followed by `passwd testuser02` to create and set a password for a second user.

7 **Create group for new users**  
   ![](./img/07.create_group_for_new_users.png)  
   Use `groupadd admin` to create a new group named "admin" for the test users.

8 **Create another group name by issuing the command group add team**  
   ![](./img/08.create_another_group_name_by_issuing_the_command_group_add_team.png) 
   Run `groupadd team` to create an additional group named "team".

9  **In the terminal window type this command to add user to admin group**  
   ![](./img/09.in_the_terminal_window_type_this_command_to_add_user_to_admin_group.png)  
   Execute `usermod -aG admin testuser01` to add testuser01 to the admin group.

10  **Run similar command to add user02**  
    ![](./img/10.run_similar_command_to_add_user02.png)  
    Run `usermod -aG admin testuser02` to add testuser02 to the admin group.

11 **Run id test user01 to verify user01 has been added to admin**  
    ![](./img/11.run_id_test_user01_to_verify_user01_has_been_added_to_admin.png) 
    Use `id testuser01` to check the user's details, confirming membership in the admin group.

12 **Run similar command to verify user02 have been added successfuly**  
    ![](./img/12.run_similar_command_to_verify_user02_have_been_added_successfuly.png) 
    Execute `id testuser02` to verify testuser02's group membership.

13 **We create files to demostrate how permission are been assigned to them**  
    ![](./img/13.we_create_files_to_demostrate_how_permission_are_been_assigned_to_them.png)  
    Prepare a directory and files to illustrate permission assignments.

14 **We execute the following commands to create two files**  
    ![](./img/14.we_execute_the_following_commands_to_create_two_files.png)  
    Run `mkdir testdirectory` to create a directory, then `touch testdirectory/file1.txt` and `touch testdirectory/file2.txt` to add two files.

15 **In the terminal window type ls ld testdirectory**  
    ![](./img/15.in_the_terminal_window_type_ls_ld_testdirectory.png)  
    Type `ls -ld testdirectory` to view the directory's details, including current permissions and ownership.

16 **Execute the following commands to change the directory ownership**  
    ![](./img/16.execute_the_following_commands_to_change_the_directory_ownership.png)  
    Use `chown testuser01:admin testdirectory` to change ownership to testuser01 and the admin group.

17 **We display the group associated with testdirectory**  
    ![](./img/17.we_display_the_group_associated_with_testdirectory.png)  
    Run `ls -ld testdirectory` or `stat testdirectory` to show the updated group association.

18 **We configure permission for the directory owners**  
    ![](./img/18.we_configure_permission_for_the_directory_owners.png) 
    Set owner permissions with `chmod u+rwx testdirectory` to grant read, write, and execute access to the owner.

19 **We grant same permission for user02**  
    ![](./img/19.we_grant_same_permission_for_user02.png)  
    Apply group permissions with `chmod g+rwx testdirectory` to allow testuser02 (in the same group) similar access.

20 **We test them by opening a new terminal**  
    ![](./img/20.we_test_them_by_opening_a_new_terminal.png)  
    Open a new terminal window to ensure group changes are applied in a fresh session.

21 **In this terminal type su testuser02 to test user02**  
    ![](./img/21.in_this_terminal_type_su_testuser02_to_test_user02.png)  
    Type `su testuser02` and enter the password to switch to testuser02.

22 **We check to see if user02 is been giving admin access**  
    ![](./img/22.we_check_to_see_if_user02_is_been_giving_admin_access.png)  
    While as testuser02, test access (e.g., `ls testdirectory` or sudo commands if configured) to verify admin/group privileges.

## Conclusion
This project illustrates fundamental access control in Linux, emphasizing users, groups, and permissions. For advanced topics, explore ACLs (Access Control Lists) or SELinux. Refer to `man` pages (e.g., `man chmod`) for detailed command options.

If issues arise, check system logs (`/var/log/auth.log`) or ensure you're using a compatible Linux distro.