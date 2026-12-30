# Disassembly Instructions (Google Nest Mini Rev 2)
> [!NOTE]
> Save all items in a plastic bag until you've got the reassembled speaker up and working.

## Hardware BOM
1. Existing Google Nest Mini Speaker V2 (see step 1 to confirm V2).

## Tools BOM
1. T6 torx bit and driver
2. Small flat head screwdriver
3. Needle nose pliers
4. Plastic bag

## Steps
1. Assess Nest speaker. These instructions are written exclusively for V2 of the speaker which you can identify by looking at the power plug.      
   * If the power plug is a barrel you have V2 (good). 
   * If the power plug is USB Micro you have V1; STOP. These instructions are not for you.
   - ![Plug ID](assets/disassembly_plug_id.png)
2. Turn over speaker to find rubber plug in the back, insdie of the keyhole slot.
   - ![Cover Plug Find](assets/disassembly_back_plug.png)
3. Insert small flathead screwdriver at edge of this soft rubber plug. Pry plug up and remove. This exposes our first screw for diassembly.
   - ![Cover Plug Remove](assets/disassembly_back_plug_remove.png)
   - ![Cover Plug Remove 2](assets/disassembly_back_plug_remove2.png)
4. Using a T6 torx bit remove this screw and set aside.
   - ![Back Screw Remove](assets/disassembly_back_screw.png)
   - ![Back Screw Remove](assets/disassembly_back_screw2.png)
5. With the screw removed now grasp the top of the speaker firmly with one hand and the base with the other hand. Turn CW to loosen a.k.a right loosey.
   - ![Loosen Cover](assets/disassembly_loosen_cover.png)
6. Carefully seperate cover from base, but they will be connected with this small ribbon cable. Grasp it at the end and pull directly away from the plug to remove and fully separate the top from the bottom. --> Set top aside for a moment while we work on the base.
   - ![Seperate Cover and remove ribbon](assets/disassembly_seperate_cover.png)
   - ![Fully Seperate](assets/disassembly_full_seperation.png)
7. Locate the 3 screws securing the small pcb in the base. Using your T6 driver remove these screws and set aside for later.
   - ![Remove power input board](assets/disassembly_remove_power_board.png)
   - ![Set power board aside](assets/disassembly_set_power_board_aside.png)
8. Locate 4 post screws (shoulder screws) that locked cover on to base. Remove these with your T6 driver and set aside for later. [!IMPORTANT!] Do NOT loose these, they will be reused with our own 3D printed based.
   - ![Remove post screws](assets/disassembly_remove_post_screws.png)
   - ![Set aside post screws](assets/disassembly_set_aside_post_screws.png)
9. Moving back to the top now.  Look at the bottom side and find the 4 screws within the mounting holes.
   - ![Remove hidden screws](assets/disassembly_remove_hidden_screws.png)
10. Seperate speaker from top cover, taking care as there are still wires attached from the speaker to the top base.  Once open firmly grasp the wire connector and pull away from board allowing the speaker to be fully seperated from the top hat.
   - ![Open, unplug, and remove top hat](assets/disassembly_open_seperate_speaker.png)
11. We now have 3 sub-assemblies on the bench.
   - ![3 Subassemblies](assets/disassembly_3_subs.png)
12. Moving to the top hat, locate the 5 screws holding the pcb's in. Using your T6 driver remove them and set aside.
   - ![Remove screws holding brains in top hat](assets/disassembly_remove_brain_screws.png)
13. Remove plate holding brain board in the top hat.
   - ![Remove plate holding brains in top hat](assets/disassembly_remove_brain_screws2.png)
14. Remove tape and metal clips. Pry up pcb and remove it as well as any remaining metal bits from the top hat.
   - ![Remove brain board](assets/disassembly_remove_brains.png)
   - ![Remove brain board](assets/disassembly_remove_brains2.png)
   - ![Remove brain board](assets/disassembly_remove_brains3.png)
   - ![Remove brain board](assets/disassembly_remove_brains4.png)
15. Re-install the speaker body in the top hat with the 4 screws that previously held them together. 
   * Note 1: There is an alignment pin and notch in one each of the posts on the speaker body and the top hat, be sure to align these.
   * Note 2: Be sure to keep speaker wire extended below the top hat for use with our new ESP32-S3 brain we will be installing.
   - ![Reinstall speaker](assets/disassembly_install_speaker.png)
   - ![Reinstall speaker](assets/disassembly_install_speaker2.png)
   - ![Reinstall speaker](assets/disassembly_install_speaker3.png)

# End of Disassembly.
Note: We will reuse the speaker and top-hat assembly as well as several of the screws removed during the disassembly proceedure. Keep all of these items together in a plastic bag until reassembly and test run with new brain is complete.
