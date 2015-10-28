![Представление примера дерева](https://www.lucidchart.com/publicSegments/view/6476aa22-7b3e-4765-a5ff-a3e8f95b2714/image.png)

Вывод btrfs-debug-tree
<pre>
node 4198400 level 1 items 2 free 119 generation 14 owner 1
fs uuid 2ee028c7-a010-48a8-b91d-2852e6e0e441
chunk uuid f618f2af-aded-4ca4-b38d-68154c5528e0
        key (EXTENT_TREE ROOT_ITEM 0) block 4222976 (1031) gen 14
        key (ROOT_TREE_DIR DIR_ITEM 2378154706) block 4235264 (1034) gen 13
leaf 4222976 items 8 free space 2234 generation 14 owner 1
fs uuid 2ee028c7-a010-48a8-b91d-2852e6e0e441
chunk uuid f618f2af-aded-4ca4-b38d-68154c5528e0
        item 0 key (EXTENT_TREE ROOT_ITEM 0) itemoff 3556 itemsize 439
                root data bytenr 4214784 level 0 dirid 0 refs 1 gen 14
                uuid 00000000-0000-0000-0000-000000000000
        item 1 key (DEV_TREE ROOT_ITEM 0) itemoff 3117 itemsize 439
                root data bytenr 4243456 level 0 dirid 0 refs 1 gen 9
                uuid 00000000-0000-0000-0000-000000000000
        item 2 key (FS_TREE INODE_REF 6) itemoff 3100 itemsize 17
                inode ref index 0 namelen 7 name: default
        item 3 key (FS_TREE ROOT_ITEM 0) itemoff 2661 itemsize 439
                root data bytenr 4218880 level 0 dirid 256 refs 1 gen 12
                uuid 00000000-0000-0000-0000-000000000000
                ctransid 12 otransid 0 stransid 0 rtransid 0
        item 4 key (FS_TREE ROOT_REF 256) itemoff 2639 itemsize 22
                root ref key dirid 256 sequence 2 name sub1
        item 5 key (FS_TREE ROOT_REF 257) itemoff 2606 itemsize 33
                root ref key dirid 256 sequence 3 name snapshot_sub1_1
        item 6 key (ROOT_TREE_DIR INODE_ITEM 0) itemoff 2446 itemsize 160
                inode generation 3 transid 0 size 0 block group 0 mode 40755 links 1
        item 7 key (ROOT_TREE_DIR INODE_REF 6) itemoff 2434 itemsize 12
                inode ref index 0 namelen 2 name: ..
leaf 4235264 items 8 free space 1508 generation 13 owner 1
fs uuid 2ee028c7-a010-48a8-b91d-2852e6e0e441
chunk uuid f618f2af-aded-4ca4-b38d-68154c5528e0
        item 0 key (ROOT_TREE_DIR DIR_ITEM 2378154706) itemoff 3958 itemsize 37
                location key (FS_TREE ROOT_ITEM -1) type DIR
                namelen 7 datalen 0 name: default
        item 1 key (CSUM_TREE ROOT_ITEM 0) itemoff 3519 itemsize 439
                root data bytenr 4227072 level 0 dirid 0 refs 1 gen 4
                uuid 00000000-0000-0000-0000-000000000000
        item 2 key (UUID_TREE ROOT_ITEM 0) itemoff 3080 itemsize 439
                root data bytenr 4255744 level 0 dirid 0 refs 1 gen 10
                uuid 04613e2d-a840-aa4a-be1e-18813ade792d
        item 3 key (256 ROOT_ITEM 0) itemoff 2641 itemsize 439
                root data bytenr 4194304 level 0 dirid 256 refs 1 gen 13
                uuid f1cf22ee-13e1-ec48-a31c-c8fa735e1fe3
                ctransid 13 otransid 9 stransid 0 rtransid 0
        item 4 key (256 ROOT_BACKREF 5) itemoff 2619 itemsize 22
                root backref key dirid 256 sequence 2 name sub1
        item 5 key (257 ROOT_ITEM 10) itemoff 2180 itemsize 439
                root data bytenr 4206592 level 0 dirid 256 refs 1 gen 10
                uuid f5969a06-a1f2-1841-a484-921f95e47cd9
                parent_uuid f1cf22ee-13e1-ec48-a31c-c8fa735e1fe3
                ctransid 9 otransid 10 stransid 0 rtransid 0
        item 6 key (257 ROOT_BACKREF 5) itemoff 2147 itemsize 33
                root backref key dirid 256 sequence 3 name snapshot_sub1_1
        item 7 key (DATA_RELOC_TREE ROOT_ITEM 0) itemoff 1708 itemsize 439
                root data bytenr 4231168 level 0 dirid 256 refs 1 gen 4
                uuid 00000000-0000-0000-0000-000000000000
chunk tree
leaf 131072 items 3 free space 3662 generation 4 owner 3
fs uuid 2ee028c7-a010-48a8-b91d-2852e6e0e441
chunk uuid f618f2af-aded-4ca4-b38d-68154c5528e0
        item 0 key (DEV_ITEMS DEV_ITEM 1) itemoff 3897 itemsize 98
                dev item devid 1 total_bytes 535822336 bytes used 12582912
        item 1 key (FIRST_CHUNK_TREE CHUNK_ITEM 0) itemoff 3817 itemsize 80
                chunk length 4194304 owner 2 type 2 num_stripes 1
                        stripe 0 devid 1 offset 0
        item 2 key (FIRST_CHUNK_TREE CHUNK_ITEM 4194304) itemoff 3737 itemsize 80
                chunk length 8388608 owner 2 type 5 num_stripes 1
                        stripe 0 devid 1 offset 4194304
extent tree key (EXTENT_TREE ROOT_ITEM 0)
leaf 4214784 items 14 free space 2985 generation 14 owner 2
fs uuid 2ee028c7-a010-48a8-b91d-2852e6e0e441
chunk uuid f618f2af-aded-4ca4-b38d-68154c5528e0
        item 0 key (0 BLOCK_GROUP_ITEM 4194304) itemoff 3971 itemsize 24
                block group used 4096 chunk_objectid 256 flags 2
        item 1 key (131072 EXTENT_ITEM 4096) itemoff 3920 itemsize 51
                extent refs 1 gen 4 flags 2
                tree block key (DEV_ITEMS DEV_ITEM 1) level 0
                tree block backref root 3
        item 2 key (4194304 EXTENT_ITEM 4096) itemoff 3869 itemsize 51
                extent refs 1 gen 13 flags 2
                tree block key (256 INODE_ITEM 0) level 0
                tree block backref root 256
        item 3 key (4194304 BLOCK_GROUP_ITEM 8388608) itemoff 3845 itemsize 24
                block group used 45056 chunk_objectid 256 flags 5
        item 4 key (4198400 EXTENT_ITEM 4096) itemoff 3794 itemsize 51
                extent refs 1 gen 14 flags 2
                tree block key (EXTENT_TREE ROOT_ITEM 0) level 1
                tree block backref root 1
        item 5 key (4206592 EXTENT_ITEM 4096) itemoff 3743 itemsize 51
                extent refs 1 gen 10 flags 2
                tree block key (256 INODE_ITEM 0) level 0
                tree block backref root 257
        item 6 key (4214784 EXTENT_ITEM 4096) itemoff 3692 itemsize 51
                extent refs 1 gen 14 flags 2
                tree block key (0 BLOCK_GROUP_ITEM 4194304) level 0
                tree block backref root 2
        item 7 key (4218880 EXTENT_ITEM 4096) itemoff 3641 itemsize 51
                extent refs 1 gen 12 flags 2
                tree block key (256 INODE_ITEM 0) level 0
                tree block backref root 5
        item 8 key (4222976 EXTENT_ITEM 4096) itemoff 3590 itemsize 51
                extent refs 1 gen 14 flags 2
                tree block key (EXTENT_TREE ROOT_ITEM 0) level 0
                tree block backref root 1
        item 9 key (4227072 EXTENT_ITEM 4096) itemoff 3539 itemsize 51
                extent refs 1 gen 4 flags 2
                tree block key (0 UNKNOWN.0 0) level 0
                tree block backref root 7
        item 10 key (4231168 EXTENT_ITEM 4096) itemoff 3488 itemsize 51
                extent refs 1 gen 4 flags 2
                tree block key (256 INODE_ITEM 0) level 0
                tree block backref root 18446744073709551607
        item 11 key (4235264 EXTENT_ITEM 4096) itemoff 3437 itemsize 51
                extent refs 1 gen 13 flags 2
                tree block key (ROOT_TREE_DIR DIR_ITEM 2378154706) level 0
                tree block backref root 1
        item 12 key (4243456 EXTENT_ITEM 4096) itemoff 3386 itemsize 51
                extent refs 1 gen 9 flags 2
                tree block key (0 DEV_STATS_ITEM 1) level 0
                tree block backref root 4
        item 13 key (4255744 EXTENT_ITEM 4096) itemoff 3335 itemsize 51
                extent refs 1 gen 10 flags 2
                tree block key (0x48ece113ee22cff1 BTRFS_UUID_KEY_SUBVOL 0xe31f5e73fac81ca3) level 0
                tree block backref root 9
device tree key (DEV_TREE ROOT_ITEM 0)
leaf 4243456 items 3 free space 3784 generation 9 owner 4
fs uuid 2ee028c7-a010-48a8-b91d-2852e6e0e441
chunk uuid f618f2af-aded-4ca4-b38d-68154c5528e0
        item 0 key (0 DEV_STATS_ITEM 1) itemoff 3955 itemsize 40
                device stats
        item 1 key (1 DEV_EXTENT 0) itemoff 3907 itemsize 48
                dev extent chunk_tree 3
                chunk objectid 256 chunk offset 0 length 4194304
        item 2 key (1 DEV_EXTENT 4194304) itemoff 3859 itemsize 48
                dev extent chunk_tree 3
                chunk objectid 256 chunk offset 4194304 length 8388608
fs tree key (FS_TREE ROOT_ITEM 0)
leaf 4218880 items 6 free space 3515 generation 12 owner 5
fs uuid 2ee028c7-a010-48a8-b91d-2852e6e0e441
chunk uuid f618f2af-aded-4ca4-b38d-68154c5528e0
        item 0 key (256 INODE_ITEM 0) itemoff 3835 itemsize 160
                inode generation 3 transid 12 size 38 block group 0 mode 40755 links 1
        item 1 key (256 INODE_REF 256) itemoff 3823 itemsize 12
                inode ref index 0 namelen 2 name: ..
        item 2 key (256 DIR_ITEM 2331741696) itemoff 3778 itemsize 45
                location key (257 ROOT_ITEM -1) type DIR
                namelen 15 datalen 0 name: snapshot_sub1_1
        item 3 key (256 DIR_ITEM 2505409169) itemoff 3744 itemsize 34
                location key (256 ROOT_ITEM -1) type DIR
                namelen 4 datalen 0 name: sub1
        item 4 key (256 DIR_INDEX 2) itemoff 3710 itemsize 34
                location key (256 ROOT_ITEM -1) type DIR
                namelen 4 datalen 0 name: sub1
        item 5 key (256 DIR_INDEX 3) itemoff 3665 itemsize 45
                location key (257 ROOT_ITEM -1) type DIR
                namelen 15 datalen 0 name: snapshot_sub1_1
checksum tree key (CSUM_TREE ROOT_ITEM 0)
leaf 4227072 items 0 free space 3995 generation 4 owner 7
fs uuid 2ee028c7-a010-48a8-b91d-2852e6e0e441
chunk uuid f618f2af-aded-4ca4-b38d-68154c5528e0
uuid tree key (UUID_TREE ROOT_ITEM 0)
leaf 4255744 items 2 free space 3929 generation 10 owner 9
fs uuid 2ee028c7-a010-48a8-b91d-2852e6e0e441
chunk uuid f618f2af-aded-4ca4-b38d-68154c5528e0
        item 0 key (0x4118f2a1069a96f5 BTRFS_UUID_KEY_SUBVOL 0xd97ce4951f9284a4) itemoff 3987 itemsize 8
                subvol_id 257
        item 1 key (0x48ece113ee22cff1 BTRFS_UUID_KEY_SUBVOL 0xe31f5e73fac81ca3) itemoff 3979 itemsize 8
                subvol_id 256
file tree key (256 ROOT_ITEM 0)
leaf 4194304 items 7 free space 3381 generation 13 owner 256
fs uuid 2ee028c7-a010-48a8-b91d-2852e6e0e441
chunk uuid f618f2af-aded-4ca4-b38d-68154c5528e0
        item 0 key (256 INODE_ITEM 0) itemoff 3835 itemsize 160
                inode generation 9 transid 12 size 8 block group 0 mode 40755 links 1
        item 1 key (256 INODE_REF 256) itemoff 3823 itemsize 12
                inode ref index 0 namelen 2 name: ..
        item 2 key (256 DIR_ITEM 2753177479) itemoff 3789 itemsize 34
                location key (257 INODE_ITEM 0) type FILE
                namelen 4 datalen 0 name: test
        item 3 key (256 DIR_INDEX 2) itemoff 3755 itemsize 34
                location key (257 INODE_ITEM 0) type FILE
                namelen 4 datalen 0 name: test
        item 4 key (257 INODE_ITEM 0) itemoff 3595 itemsize 160
                inode generation 12 transid 13 size 4 block group 0 mode 100644 links 1
        item 5 key (257 INODE_REF 256) itemoff 3581 itemsize 14
                inode ref index 2 namelen 4 name: test
        item 6 key (257 EXTENT_DATA 0) itemoff 3556 itemsize 25
                inline extent data size 4 ram 4 compress 0
file tree key (257 ROOT_ITEM 10)
leaf 4206592 items 2 free space 3773 generation 10 owner 257
fs uuid 2ee028c7-a010-48a8-b91d-2852e6e0e441
chunk uuid f618f2af-aded-4ca4-b38d-68154c5528e0
        item 0 key (256 INODE_ITEM 0) itemoff 3835 itemsize 160
                inode generation 9 transid 9 size 0 block group 0 mode 40755 links 1
        item 1 key (256 INODE_REF 256) itemoff 3823 itemsize 12
                inode ref index 0 namelen 2 name: ..
data reloc tree key (DATA_RELOC_TREE ROOT_ITEM 0)
leaf 4231168 items 2 free space 3773 generation 4 owner 18446744073709551607
fs uuid 2ee028c7-a010-48a8-b91d-2852e6e0e441
chunk uuid f618f2af-aded-4ca4-b38d-68154c5528e0
        item 0 key (256 INODE_ITEM 0) itemoff 3835 itemsize 160
                inode generation 3 transid 0 size 0 block group 0 mode 40755 links 1
        item 1 key (256 INODE_REF 256) itemoff 3823 itemsize 12
                inode ref index 0 namelen 2 name: ..
total bytes 535822336
bytes used 49152
uuid 2ee028c7-a010-48a8-b91d-2852e6e0e441
Btrfs v3.12
</pre>