
 p.help.Add("IPA.Image.NegativeGradient  # True/False. \r\n If true, an image is drawn with negative gradient. \r\n This parameter is a counterpart of 'IPA.Image.PositiveGradient'");
                p.help.Add("IPA.Image.PositiveGradient  # True/False.  \r\n If true, an image is drawn with positive gradient. \r\n This parameter is a counterpart of 'IPA.Image.NegativeGradient'");
                p.help.Add("IPA.Image.LinearScale  # True/False. \r\n If true, an image is drawn with liner-scale. \r\n This parameter is a counterpart of 'IPA.Image.LogScale'");
                p.help.Add("IPA.Image.LogScale   # True/False. \r\n If true, an image is drawn with log-scale. \r\n This parameter is a counterpart of 'IPA.Image.LinerScale'");
                p.help.Add("IPA.Image.GrayScale  # True/False. \r\n If true, an image is drawn with gray-scale. \r\n This parameter is a counterpart of 'IPA.Image.ColorScale'");
                p.help.Add("IPA.Image.ColorScale  # True/False. \r\n If true, an image is drawn with color-scale. \r\n This parameter is a counterpart of 'IPA.Image.GrayScale'");
                p.help.Add("IPA.Image.Maximum  #  Float. \r\n Set/get maximum level of brightness.");
                p.help.Add("IPA.Image.Minimum  # Float. \r\n Set/get miniimum level of brightness.");
                p.help.Add("IPA.Image.CanvasMagnification # Float. \r\n Set/get magnification of image");
                p.help.Add("IPA.Image.SetCanvasSize(int Width, int Height)  # Set canvas size (width and height) of picture box in pixel unit.");

     p.help.Add("IPA.Mask.MaskSpots() # Mask spots.");
                p.help.Add("IPA.Mask.ClearMask() # Clear the current masks.");
                p.help.Add("IPA.Mask.MaskAll() # Mask all area.");
                p.help.Add("IPA.Mask.InvertMask() # Invert the current mask state.");
                p.help.Add("IPA.Mask.MaskTop() # Mask the top half area.");
                p.help.Add("IPA.Mask.MaskBottom() # Mask the bottom half area.");
                p.help.Add("IPA.Mask.MaskRight() # Mask the right half area.");
                p.help.Add("IPA.Mask.MaskLeft() # Mask the left half area.");

     p.help.Add("IPA.Profile.GetProfile() # Get profile.");
                p.help.Add("IPA.Profile.GetProfile(string filename) # Get profile. \r\n Profile will be saved to the assigned filename");
                p.help.Add("IPA.Profile.ConcentricIntegration # True/False. \r\n If true, the image will be \r\n integrated concentrically (2θ-intensity).");
                p.help.Add("IPA.Profile.RadialIntegration # True/False. \r\n If true, the image will be \r\nintegrated radially (pizza-cut).");
                p.help.Add("IPA.Profile.FindCenterBeforeGetProfile # True/False. \r\n If true, 'Find Center' will be \r\n executed before 'Get Profile'");
                p.help.Add("IPA.Profile.FindSpotsBeforeGetProfile  # True/False. \r\n If true, 'Mask Spots' will be \r\n executed before 'Get Profile'");
                p.help.Add("IPA.Profile.SendProfileViaClipboard  # True/False. \r\n If true, the profile will be sent to PDIndexer via clipboard");
                p.help.Add("IPA.Profile.SaveProfileAfterGetProfile  # True/False. \r\n If true, the profile will be saved after 'Get Profile'");
                p.help.Add("IPA.Profile.SaveProfileAsPDI   # True/False. \r\n If true, the profile will be saved as PDI format");
                p.help.Add("IPA.Profile.SaveProfileAsCSV  # True/False. \r\n If true, the profile will be saved as CSV format");
                p.help.Add("IPA.Profile.SaveProfileAsTSV  # True/False. \r\n If true, the profile will be saved as TSV format");
                p.help.Add("IPA.Profile.SaveProfileAsGSAS  # True/False. \r\n If true, the profile will be saved as GSAS format");

      p.help.Add("IPA.IntegralProperty.ConcentricIntegration # True/False. \r\n If true, the image will be \r\n integrated concentrically (2θ-intensity).");
                p.help.Add("IPA.IntegralProperty.RadialIntegration # True/False. \r\n If true, the image will be \r\nintegrated radially (pizza-cut or cake-pattern).");
                p.help.Add("IPA.IntegralProperty.ConcentricStart # Float. \r\n Set/get start value for concentric integration mode.");
                p.help.Add("IPA.IntegralProperty.ConcentricEnd # Float. \r\n Set/get end value for concentric integration mode.");
                p.help.Add("IPA.IntegralProperty.ConcentricStart # Float. \r\n Set/get step value for concentric integration mode.");
                p.help.Add("IPA.IntegralProperty.ConcentricUnit # Integer. \r\n Set/get a unit of concentric integration mode. 0: Angle(°), 1: d-spacing(Å), 2: Length (mm)");
                p.help.Add("IPA.IntegralProperty.RadialRadius # Float. \r\n Set/get a donut radius for radial integration mode");
                p.help.Add("IPA.IntegralProperty.RadialWidth # Float. \r\n Set/get a donut width for radial integration mode");
                p.help.Add("IPA.IntegralProperty.RadialStep # Float. \r\n Set/get a sector angle (sweep step) for radial integration mode");
                p.help.Add("IPA.IntegralProperty.RadialUnit # Integer. \r\n Set/get a unit of concentric integration mode. 0: Angle(°), 2: d-spacing(Å)");
      
      
               p.help.Add("IPA.Wave.SetWaveLength(float wavelength) # Set wavelength (float value) of incident beam in nm unit.");
                p.help.Add("IPA.Wave.WaveLength           # Float. \r\n Set/get wavelength of incident beam in nm unit.");
  
      p.help.Add("IPA.File.GetFileName() # Get a fil name. \r\n Returned string is a full path of the selected file.");
                p.help.Add("IPA.File.GetFileNames() # Get filenames. \r\n Returned value is a string array, \r\n each of which is a full path of selected files.");
                p.help.Add("IPA.File.GetAllFileNames() # Get all file names in the directory. \r\n Returned value is a string array, \r\n each of which is a full path of selected files.");
                p.help.Add("IPA.File.GetDirectoryPath() # Get a directory path.\r\n Returned string is a full path to the filename.\r\n If filename is omitted, selection dialog will open.");

                p.help.Add("IPA.File.ReadImage(string filename)          # Read image file. \r\n If filename is omitted, selection dialog will open.");
                p.help.Add("IPA.File.ReadImageHDF(string filename, bool Normarize) # Read HDF5 image file. \r\n If filename is omitted, selection dialog will open.");
                p.help.Add("IPA.File.SaveImageAsTIFF(string filename)    # Save image file as Tiff format. \r\n If filename is omitted, selection dialog will open.");
                p.help.Add("IPA.File.SaveImageAsPNG(string filename)     # Save image file as PNG format. \r\n If filename is omitted, selection dialog will open.");
                p.help.Add("IPA.File.SaveImageAsIPA(string filename)     # Save image file as IPA format. \r\n If filename is omitted, selection dialog will open.");

                p.help.Add("IPA.File.ReadParameter(string filename)      # Read parameter file. \r\n If filename is omitted or invalid, selection dialog will open.");
                p.help.Add("IPA.File.SaveParameter(string filename)      # Save parameter file. \r\n If filename is omitted or invalid, selection dialog will open.");
                p.help.Add("IPA.File.ReadMask(string filename)           # Read mask file. \r\n If filename is omitted or invalid, selection dialog will open.");
                p.help.Add("IPA.File.SaveMask(string filename)           # Save mask file. \r\n If filename is omitted or invalid, selection dialog will open.");


p.help.Add("IPA.Sequential.SequentialImageMode # True/False. Get whether the current file is sequential image or not.");
                p.help.Add("IPA.Sequential.Count # Integer.\r\n  Get the number of images");
                p.help.Add("IPA.Sequential.SelectedIndex # Integer. \r\n Set or get the selected index of the current sequential image.");
                p.help.Add("IPA.Sequential.SelectedIndices # Array of itegers (like 1,3,5,9). \r\n Set or get the selected indices of the current sequential image.");

                p.help.Add("IPA.Sequential.SelectIndex(int index) # Set number of selected index.");
                p.help.Add("IPA.Sequential.AppendIndex(int index) # Append selected index to current selections.");

                p.help.Add("IPA.Sequential.SelectIndices(int Start,int End) # Set selected indices (from int_Start to int_End).");
                p.help.Add("IPA.Sequential.AppendIndices(int Start,int End) # Append indices (from int_Start to int_End) to current selections");

                p.help.Add("IPA.Sequential.MultiSelection # True/False. \r\n Set or get the state of multi-selection mode.");
                p.help.Add("IPA.Sequential.Averaging # True/False. \r\n Set or get the state of averaging mode .");

                p.help.Add("IPA.Sequential.Target_SelectedImages # True/False. \r\n If set true, the selected images are targets for 'Get Profile'.");
                p.help.Add("IPA.Sequential.Target_AllImages # True/False. \r\n If set true, all images are targets for 'Get Profile'.");
                p.help.Add("IPA.Sequential.Target_TopmostImage # True/False. \r\n If set true, the topmost image will be target for 'Get Profile'.");
        

      p.help.Add("IPA.Detector.SetCenter(float X, float Y) # Set center (direct spot) position in pixel unit.");
                p.help.Add("IPA.Detector.CenterX # Float. \r\n Set or get X value of center (direct spot) position in pixel unit.");
                p.help.Add("IPA.Detector.CenterY # Float. \r\n Set or get Y value of center (direct spot) position in pixel unit.");
                p.help.Add("IPA.Detector.CameraLength # Float. \r\n Set or get camera length in mm unit.");
                p.help.Add("IPA.Detector.PixelSizeX  # Float. \r\n Set or get pixel X value (pixel width) in mm unit.");
                p.help.Add("IPA.Detector.PixelSizeY  # Float. \r\n Set or get pixel Y value (pixel height) in mm unit.");
                p.help.Add("IPA.Detector.PixelKsi  # Float. \r\n Set or get pixel Ksi value (pixel height) in degree unit.");
                p.help.Add("IPA.Detector.TiltPhi  # Float. \r\n Set or get tilt phi value in degree unit.");
                p.help.Add("IPA.Detector.TiltTau  # Float. \r\n Set or get tilt tau value in degree unit.");
      
