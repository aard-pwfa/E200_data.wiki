    % ================================
    % Data set to load
    % ================================
    filename = 'nas/nas-li20-pm00/E209/2015/20150417/E209_16098/E209_16098.mat';
    
    % ================================
    % Load dataset
    % ================================
    data = E200_load_data(filename,'E209');
    
    IP2B_struct = data.raw.images.IP2B;
    
    % ================================
    % Get UIDS
    % ================================
    first_10_uids = IP2B_struct.UID(1:10);
    
    % ================================
    % Get Images from UIDs
    % ================================
    [img img_bg] = E200_load_images(IP2B_struct,first_10_uids);
    
    resolution = IP2B_struct.RESOLUTION(1);
    display(['Resolution is: ' num2str(resolution) ' um/px']);
    
    % ================================
    % Get Pyro data from UIDs
    % ================================
    pyro_struct = data.raw.scalars.PMTR_LA20_10_PWR;
    pyro_data   = E200_api_getdat(pyro_struct,first_10_uids);
    
    % ================================
    % Plot pyro data
    % ================================
    plot(pyro_data)
    
    % ================================
    % Plot pyro data
    % ================================
    laser_on_uids = pyro_struct.UID(pyro_struct.dat > 6)
    
    % ================================
    % Intersect with image UIDs
    % ================================
    image_laser_on_uids = intersect(laser_on_uids, IP2B_struct.UID);
    
    % ================================
    % Load first laser on UID
    % ================================
    img = E200_load_images(IP2B_struct,image_laser_on_uids(1));
    
    % ================================
    % Show image
    % ================================
    figure;
    imagesc(img{1})
    
    % ================================
    % Load UIDs for step with interferometer
    % position = 9.4800
    % ================================
    stepvalue_struct = data.raw.scalars.step_value;
    interferometer_9p4800_uid = E200_api_getUID(stepvalue_struct,9.4800);
    
    image_interferometer_9p4800_uid = intersect(laser_on_uids, IP2B_struct.UID);
    img = E200_load_images(IP2B_struct,image_interferometer_9p4800_uid(1));
    
    figure;
    imagesc(img{1})