![](https://user-images.githubusercontent.com/50978837/120944312-caf02d80-c76e-11eb-83d1-6f4634e9cd5a.png)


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
 CREATE TABLE `dir_tree` (
   `tree_id` INT NOT NULL AUTO_INCREMENT,
   `base_dir_id` INT NOT NULL,
   `parent_tree_id` INT NOT NULL DEFAULT 0,
   `depth` tinyint NOT NULL DEFAULT 0,
   `dir_name` varchar(100) NOT NULL,
   `full_path` varchar(200) NOT NULL,
   PRIMARY KEY (`tree_id`),
   CONSTRAINT `base_tree__contents` FOREIGN KEY (`base_dir_id`) REFERENCES `base_dir` (`base_dir_id`) ON DELETE CASCADE
 ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
</code>

<code>
 CREATE TABLE `contents` (
   `contents_id` INT NOT NULL AUTO_INCREMENT,
   `base_dir_id` INT NOT NULL,
   `tree_id` INT NOT NULL,
   `contents_name` varchar(100) NOT NULL,
   `dubbing_flag` char(1) NOT NULL DEFAULT 'N',
   `modify_date` datetime NOT NULL DEFAULT current_timestamp,
   PRIMARY KEY (`contents_id`),
   CONSTRAINT `base_dir__contents` FOREIGN KEY (`base_dir_id`) REFERENCES `base_dir` (`base_dir_id`) ON DELETE CASCADE,
   CONSTRAINT `dir_tree__contents` FOREIGN KEY (`tree_id`) REFERENCES `dir_tree` (`tree_id`) ON DELETE CASCADE
 ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
</code>

<code>
INSERT INTO base_dir (dir_name, dir_path, contents_depth, series_depth, dubbing_check_flag, env) VALUES
('drama2', '/volume2/drama2', 1,1,'N','prd' ),
('예능', '/volume2/예능', 1,1,'N','prd' ),
('animation', '/volume1/animation', 2,2,'N','prd' ),
('movie', '/volume2/movie', 2,1,'N','prd' ),
('documentary', '/volume1/documentary', 1,0,'N','prd' ),
('drama2', '/Users/dennis/developer/workspace/streaming-ms-batch/sample_dir/drama2', 1,1,'N','dev' ),
('예능', '/Users/dennis/developer/workspace/streaming-ms-batch/sample_dir/예능', 1,1,'N','dev' ),
('animation', '/Users/dennis/developer/workspace/streaming-ms-batch/sample_dir/animation', 2,2,'N','dev' ),
('movie', '/Users/dennis/developer/workspace/streaming-ms-batch/sample_dir/movie', 2,1,'N','dev' ),
('documentary', '/Users/dennis/developer/workspace/streaming-ms-batch/sample_dir/documentary', 1,0,'N','dev' )
;
</code>

<code>
INSERT INTO dir_tree (base_dir_id, dir_name, full_path) 
SELECT base_dir_id, dir_name, dir_name
FROM base_dir
;
</code>


</pre>
