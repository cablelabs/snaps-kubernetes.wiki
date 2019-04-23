Before you begin, enable SR-IOV on the NIC that you wish to use.  These are direction for the Mellanox NIC. https://community.mellanox.com/s/article/how-to-configure-sr-iov-for-mellanox-connectx--174--4-5-adapter-cards-family-on-esxi-6-5-6-7-server--native-ethernet-x

Look at the multus and sriov configuration in:  https://github.com/cablelabs/snaps-kubernetes/blob/master/doc/sample_config.yaml

Additional directions for SRIOV with Multus can be found here. This includes examples for how to configure and test a pod. https://github.com/intel/sriov-network-device-plugin

The Multus documents are here: https://github.com/intel/multus-cni

