   - In the Cloud Shell, the user executed PowerShell commands to create a new Azure VM. The commands included specifying the VM name, resource group, location, and other necessary parameters.

   Example command:
   ```powershell
   New-AzVm `
     -ResourceGroupName "myResourceGroup" `
     -Name "myVM" `
     -Location "EastUS" `
     -VirtualNetworkName "myVnet" `
     -SubnetName "mySubnet" `
     -SecurityGroupName "myNetworkSecurityGroup" `
     -PublicIpAddressName "myPublicIpAddress" `
     -OpenPorts 3389,80,443
   ```
