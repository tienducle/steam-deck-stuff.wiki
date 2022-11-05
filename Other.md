# Enable TRIM
`sudo systemctl enable --now fstrim.timer`

## (Optional) Run TRIM immediately
`sudo fstrim -av`

# Reduce swappiness
`echo "vm.swappiness=1" | sudo tee /etc/sysctl.d/swappiness.conf`