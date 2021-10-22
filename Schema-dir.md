![](https://user-images.githubusercontent.com/50978837/138445357-77cabbbc-b066-4ff4-b013-d0cf1c6d355c.png)


<pre>
<code>
 CREATE TABLE `base_dir` (
    `base_dir_id` INT NOT NULL auto_increment,
    `dir_name` varchar(30) NOT NULL,
    `dir_path` varchar(100) NOT NULL,
    `contents_depth` TINYINT DEFAULT 1,
    `series_depth` TINYINT NOT NULL DEFAULT 0,
    `dubbing_check_flag` char(1) NOT NULL DEFAULT 'N',
    `env` char(3) NOT NULL,
    PRIMARY KEY (`base_dir_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
</code>


<code>
CREATE TABLE `contents` (
  `contents_id` int(11) NOT NULL AUTO_INCREMENT,
  `base_dir_id` int(11) NOT NULL,
  `tree_id` int(11) NOT NULL,
  `contents_name` varchar(100) NOT NULL,
  `full_path` varchar(200) NOT NULL DEFAULT '',
  `dubbing_flag` char(1) NOT NULL DEFAULT 'N',
  `modify_date` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`contents_id`),
  KEY `base_dir__contents` (`base_dir_id`),
  CONSTRAINT `base_dir__contents` FOREIGN KEY (`base_dir_id`) REFERENCES `base_dir` (`base_dir_id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
</code>



구축전 필요 사전 데이터
<code>
INSERT INTO base_dir (dir_name, dir_path, contents_depth, series_depth, dubbing_check_flag, env) VALUES
('드라마', '/volume2/drama', 1,1,'N','prd' ),
('예능', '/volume2/예능', 1,1,'N','prd' ),
('애니메이션', '/volume1/animation', 2,2,'N','prd' ),
('영화', '/volume2/movie', 2,1,'N','prd' ),
('다큐멘터리', '/volume1/documentary', 1,0,'N','prd' ),
('drama2', '/Users/dennis/developer/workspace/streaming-ms-batch/sample_dir/drama2', 1,1,'N','dev' ),
('예능', '/Users/dennis/developer/workspace/streaming-ms-batch/sample_dir/예능', 1,1,'N','dev' ),
('animation', '/Users/dennis/developer/workspace/streaming-ms-batch/sample_dir/animation', 2,2,'N','dev' ),
('movie', '/Users/dennis/developer/workspace/streaming-ms-batch/sample_dir/movie', 2,1,'N','dev' ),
('documentary', '/Users/dennis/developer/workspace/streaming-ms-batch/sample_dir/documentary', 1,0,'N','dev' )
;
</code>




</pre>
