# Install dependencies
sudo apt install -y wget lz4 pv

# Create snapshot directory
mkdir -p ~/snapshot
cd ~/snapshot

# Download pruned snapshot with progress
wget -c https://stable-snapshot.s3.eu-central-1.amazonaws.com/snapshot.tar.lz4

# Alternative: Download with resume support
curl -C - -o snapshot.tar.lz4 https://stable-snapshot.s3.eu-central-1.amazonaws.com/snapshot.tar.lz4

# Remove old data
rm -rf ~/.stabled/data/*

# Extract snapshot with progress indicator
pv snapshot.tar.lz4 | tar -I lz4 -xf - -C ~/.stabled/

# Alternative extraction without pv
tar -I lz4 -xvf snapshot.tar.lz4 -C ~/.stabled/

# Clean up
rm snapshot.tar.lz4
