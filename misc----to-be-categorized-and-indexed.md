Pytorch stores tensors in channel-first format, so a 3 channel image is a tensor of shape (3, H, W). 
Matplotlib expects data to be in channel-last format i.e. (H, W, 3). 
Reshaping does not rearrange the dimensions, for that you need Tensor.permute.